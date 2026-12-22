# Redmi K60 Pro (socrates) 内核云编译 · BakaSU + SUSFS

基于 GitHub Actions 的 **Redmi K60 Pro（代号 `socrates`，骁龙 8 Gen2 / sm8550）** 内核云端构建仓库。
克隆 LineageOS 官方内核树，注入 BakaSU 与 SUSFS，用纯 LLVM 工具链编译，产出可直接卡刷的 AnyKernel3 包。

不需要本地环境，Fork 本仓库 → Actions 里点 Run workflow → 下载产物刷机。

---

## 一、分支与版本对照

四条 workflow 对应 LineageOS 内核仓库的四个分支。**内核版本、基线、工具链均为实测数据**（来源：`LineageOS/android_kernel_xiaomi_sm8550` 各分支的 `Makefile` 与 `build.config.constants`，经 GitHub Contents API 读取解码；分支清单经 `git ls-remote` 确认）。

| Workflow 文件 | 内核分支 | 内核版本 | ACK 基线 | 工具链 | 构建验证状态 |
|---|---|---|---|---|---|
| `build-socrates-lineage-21.yml` | `lineage-21` | 5.15.152 | android14-5.15 | AOSP Clang r450784e | ✅ 全树编译通过 |
| `build-socrates-lineage-22.2.yml` | `lineage-22.2` | 5.15.189 | android14-5.15 | AOSP Clang r450784e | ✅ 全树编译通过 |
| `build-socrates-lineage-23.2.yml` | `lineage-23.2` | 5.15.211 | android13-5.15 | AOSP Clang r450784e | ✅ 全树编译通过 |
| `build-socrates-lineage-24.0.yml` | `lineage-24.0` | 5.15.227 | android13-5.15 | AOSP Clang r450784e | ✅ 全树编译通过 |

几点需要特别注意：

- **分支名是 `lineage-21`，不是 `lineage-21.0`。** 仓库里不存在后者，填错会直接 clone 失败。
- 完整分支列表：`lineage-21`、`lineage-22.0`、`lineage-22.1`、`lineage-22.2`、`lineage-23.0`、`lineage-23.1`、`lineage-23.2`、`lineage-24.0`。其中 `22.0` 与 `22.1` 指向同一个 commit，需要的话改一下 workflow 里的 `default` 和 `CCACHE_KEY` 即可复用。
- lineage-24.0和lineage-23.2分支的内核基线都是 **android14-5.15**，所以 SUSFS 补丁默认分支统一用 `gki-android14-5.15`。lineage-21和lineage-22.2分支的内核基线都是 **android13-5.15**，所以 SUSFS 补丁默认分支统一用 `gki-android13-5.15`。其余请自行测试
- 「24.0 全树编译通过」的含义见 [排障](#五已知坑与排障) 第 1 条：`LTO vmlinux.o` 与 `MODPOST` 均已跑过，BakaSU + SUSFS 的代码本身没有编译错误。

---

## 二、集成了什么

| 组件 | 来源 | 接入方式 |
|---|---|---|
| 内核源码 | `LineageOS/android_kernel_xiaomi_sm8550` | `git clone --depth=1` 指定分支 |
| BakaSU | `Baka-SU/BakaSU` | 官方 `kernel/setup.sh` 软链到 `drivers/kernelsu` |
| SUSFS | `gitlab.com/simonpunk/susfs4ksu` | 打内核侧补丁 + 拷贝 `include/linux/susfs*.h` 与 `fs/susfs.c` |
| 打包 | `osm0sis/AnyKernel3` | 生成 `anykernel.sh`，只替换 `boot` 分区里的 Image |
| 工具链 | AOSP Clang `r450784e`（clang 14.0.7） | googlesource 稀疏克隆，可换自备直链或 apt 兜底 |

配置合并顺序：`gki_defconfig` → `vendor/socrates_GKI.config` → 脚本自定义片段 → `olddefconfig`。

构建全程 `LLVM=1 LLVM_IAS=1 LD=ld.lld`，**不依赖 GCC**。

---

## 三、使用方法

1. 把 `.yml` 放进你仓库的 `.github/workflows/` 目录。或fork
2. **Actions** 标签页 → 左侧选中对应 workflow → **Run workflow** → 按需勾选参数 → 绿色按钮运行。
3. 构建完成后：
   - **Artifacts** 区下载 `socrates-..._日期.zip`（AnyKernel3 卡刷包）或单独的 `Image`。
   - 勾选 `release` 的话，产物会同时发布到仓库的 **Releases**。
   - 无论成功失败，都会有一个 `kernel-build-log-<run号>`，是完整编译日志。

### 关键参数

| 参数 | 默认 | 说明 |
|---|---|---|
| `ksu_enabled` | ✅ | 是否集成 BakaSU |
| `bakasu_ref` | `main` | BakaSU 分支或 tag，生产建议锁 `v1.x.x` |
| `hook_method` | `tracepoint` | GKI2 5.15 推荐 tracepoint；`manual` 需自行通过 hook 校验 |
| `susfs_enabled` | ✅ | 集成 SUSFS（依赖 `ksu_enabled`，关掉会直接报错） |
| `susfs_branch` | `gki-android13-5.15` | 与本内核基线匹配，一般不用改 |
| `thin_lto` | ❌ | 改用 Thin LTO。Full LTO 链接阶段峰值内存高，runner 吃紧时开启 |
| `disable_cfi` | ❌ | 关闭 CFI。**仅在 CFI 与补丁冲突导致失败时才动**，安全性下降 |
| `btf_mode` | `auto` | `auto`：有可用 pahole 就保留 BTF，缺了自动关闭；`disable`：强制关闭，省内存和时间 |
| `fake_enabled` | ✅ | 内核版本信息伪装（EXTRAVERSION / 编译器字符串 / KBUILD_BUILD_*） |
| `ccache_enabled` | ✅ | 编译缓存 |
| `ccache_update` | ❌ | **改过编译配置后请勾选**，清掉旧缓存重建 |
| `build_dtbs` | ❌ | 本仓库不含 K60 Pro 设备树，开启也编不出 dtb，见下文 |
| `clang_url` | 空 | 自备 AOSP Clang 压缩包直链，googlesource 抽风时用 |

其余参数（`kernel_suffix`、`kbuild_build_*`、`fake_extraversion`、`fake_compiler`、`use_anykernel`、`release`、`susfs_ksu_patch`）留空/默认即可。

---

## 四、刷机

K60 Pro 是 GKI 2.0 设备，`boot.img` 里只有内核 Image，设备树在 `dtbo` / `vendor_boot` 分区。
所以本包**只替换 Image，不动 dtb / dtbo**，`build_dtbs` 也因此默认关闭 —— 打开后若编不出 dtb，脚本只给 warning 不会中断构建。

1. 先解锁 bootloader（会清空整机数据）。
2. **务必用 TWRP/MT 备份原厂 `boot.img`** —— 这是 bootloop 后唯一的退路。
3. 进第三方 Recovery，刷 `socrates-*.zip`。
4. 重启后安装与内核版本匹配的 BakaSU Manager。

---

## 五、已知坑与排障

脚本已经内置了自愈逻辑，但了解成因有助于判断日志。

### 1. `pahole is not available` → BTF 生成失败

```
BTF  .tmp_vmlinux.btf: pahole (pahole) is not available
Failed to generate BTF for vmlinux
make[1]: *** [Makefile:1376: vmlinux] Error 1
```

**这是最容易踩的坑**，而且极具迷惑性 —— 报错发生在 `LTO vmlinux.o`、`MODPOST` 都通过之后，看起来像内核代码错了，实际只是宿主机缺工具。

- **原因**：`gki_defconfig` 开了 `CONFIG_DEBUG_INFO_BTF`，生成 `.BTF` 段需要 `pahole`，它由 Ubuntu 的 **`dwarves`** 包提供，GitHub runner 上默认没有。跟 LTO、跟你的补丁都没关系。
- **解决**：脚本第 1 步已安装 `dwarves`，并在编译前新增「准备 pahole（BTF）」自愈步骤 —— 版本低于 1.16 就从 kernel.org 现编 pahole v1.27，仍不行则自动关闭 `CONFIG_DEBUG_INFO_BTF` 继续编译，只损失一个 `.BTF` 段，不影响启动。
- **想快**：直接把 `btf_mode` 设为 `disable`。

### 2. swap 加不上

GitHub runner 自带的 `/swapfile`（约 3G）开机就已挂载，覆写会报 `Text file busy`。
脚本改为**另建** `/swapfile-kbuild`，大小按磁盘可用量动态计算（上限 24G，预留 8G 给源码/工具链/out）。日志里 `free -h` 的 Swap 应该远大于 3.0Gi，如果还是 3.0Gi 说明这一步没生效。

### 3. Thin LTO 没切换成功

`gki_defconfig` 里是 `CONFIG_LTO_CLANG_FULL=y`，而 `merge_config.sh -m` 只做追加，Kconfig choice 不保证按预期切换。
脚本显式写入 `# CONFIG_LTO_CLANG_FULL is not set` + `# CONFIG_LTO_NONE is not set`，并在 `olddefconfig` 后自检：**勾了 thin 却仍是 FULL 就直接报错退出**，不会白跑二十几分钟。

### 4. SUSFS 补丁应用失败

`fs/stat.c` 在不同 5.15 小版本上上下文有差异（例如多了 `if (error) goto out_path;`）。脚本会 grep 判定后自动给补丁补上下文，`git apply` 失败还有 `patch --fuzz=3` 兜底。
两级兜底都失败时，切换 `susfs_branch`（`gki-android13-5.15` ↔ `gki-android14-5.15`）重试。

### 5. ccache 命中率极低

实测命中率不足 1%，因为每次改动 `.config` / 编译参数都会让缓存整体失效。
**改过配置后请勾 `ccache_update`** 清掉旧缓存，否则只是占空间不提速。

### 6. 看日志的正确姿势

失败时展开「编译内核」步骤，日志末尾有四组自动诊断：

- **① 真正的报错** —— 全部 `error:` / `ld.lld:` / `undefined symbol` / `pahole` 等匹配行
- **② 第一条报错的上下文** —— ±20 行
- **③ 是不是 OOM** —— `dmesg` 过滤，没有 OOM 记录会明确告诉你不是内存问题
- **④ 磁盘**

再配合 `kernel-build-log` artifact 看完整输出。

---

## 六、本地复现

```bash
git clone --depth=1 -b lineage-24.0 \
  https://github.com/LineageOS/android_kernel_xiaomi_sm8550 kernel
cd kernel

# 集成 BakaSU
curl -LSs https://raw.githubusercontent.com/Baka-SU/BakaSU/main/kernel/setup.sh | bash -s main

# 编译（需 clang/lld/llvm 14、dwarves、libelf-dev 等）
make O=out ARCH=arm64 CC=clang LD=ld.lld LLVM=1 LLVM_IAS=1 \
     CLANG_TRIPLE=aarch64-linux-gnu- gki_defconfig
make O=out ARCH=arm64 CC=clang LD=ld.lld LLVM=1 LLVM_IAS=1 \
     CLANG_TRIPLE=aarch64-linux-gnu- -j$(nproc) Image
```

产物在 `out/arch/arm64/boot/Image`。

---

## 七、风险与免责声明

- 刷入第三方内核需要解锁 bootloader，**会清空整机数据**，并可能使保修失效。
- 操作不当会导致 bootloop。请务必备份原厂 `boot.img` 并掌握救砖手段后再刷。
- BakaSU / SUSFS 属于 root 与隐藏方案，可能影响设备安全等级，并导致部分应用（银行、支付、游戏反作弊）异常。
- 本项目仅供学习研究，使用者需自行承担全部后果。

---

## 八、上游项目

- 内核源码：<https://github.com/LineageOS/android_kernel_xiaomi_sm8550>
- BakaSU：<https://github.com/Baka-SU/BakaSU>
- SUSFS：<https://gitlab.com/simonpunk/susfs4ksu>
- AnyKernel3：<https://github.com/osm0sis/AnyKernel3>
- AOSP Clang 预编译工具链：<https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86>
- pahole / dwarves：<https://git.kernel.org/pub/scm/devel/pahole/pahole.git>

感谢以上项目的维护者。
