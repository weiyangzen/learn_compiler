# Research: sources/linux/arch/arm/Makefile

## Purpose
This is the main ARM architecture build-control file. It sets compiler, assembler, and linker flags; chooses ISA/ABI/tuning options; maps configuration symbols to machine directories; defines the default kernel image target; and wires ARM-specific preparation and install targets into top-level `make`.

## Important APIs/data structures
- Core flag variables include `LDFLAGS_vmlinux`, `KBUILD_CFLAGS`, `KBUILD_AFLAGS`, `CFLAGS_ABI`, `CFLAGS_ISA`, `AFLAGS_ISA`, and `TEXT_OFFSET`.
- The `arch-*`, `cpp-*`, and `tune-*` maps derive compiler options from CPU generation and tuning symbols.
- `machine-*` maps configuration symbols to `arch/arm/mach-*` directories.
- `KBUILD_IMAGE` chooses between `arch/arm/boot/xipImage` and `arch/arm/boot/zImage`.
- Targets such as `all`, `zImage`, `Image`, `bootpImage`, `uImage`, `install`, and `multi_v7_lpae_defconfig` are declared here.

## Control flow
- The file first establishes endianness, ABI, frame-pointer, unwinder, and ISA selection flags.
- It then derives compiler architecture/tuning options from selected CPU symbols and exports `TEXT_OFFSET`, `GZFLAGS`, and `MMUEXT`.
- Machine config symbols are converted into directory names for `core-y`, which is how platform-specific code is compiled.
- The default target becomes either `zImage` or `xipImage`, and boot image requests are forwarded into `arch/arm/boot/Makefile`.
- Optional preparation logic computes stack protector TLS/plugin offsets from generated asm offsets when per-task stack protector is enabled.

## Dependencies
- Consumes many config values from `arch/arm/Kconfig`, especially CPU family, endianness, ABI, XIP, THUMB2, unwinder, and platform symbols.
- Feeds the boot subtree and relies on generated headers such as `include/generated/asm-offsets.h`.
- Integrates with top-level Kbuild variables and helper macros from the generic build system.

## Integration points
- This file is the main interface between ARM configuration state and the generic build system.
- It determines which `mach-*` directories are compiled, what instruction set the compiler emits, and which boot artifact becomes the default top-level result.
- Downstream boot Makefiles rely on exported `TEXT_OFFSET` and related variables.

## Risks
- Toolchain-flag changes here can invalidate whole architecture builds, especially old ARM ISA combinations, THUMB2 kernel mode, or big-endian variants.
- Machine-directory mapping is fragile: a wrong `machine-*` entry would silently omit platform code.
- Several options intentionally generate specialized images (`XIP_KERNEL`, `STACKPROTECTOR_PER_TASK`) and require matching support elsewhere.

## Test/build signals
- Build logs should show expected `-march`, `-mtune`, endianness, and ABI flags.
- Successful generation of `zImage` or `xipImage` through `all` is the main artifact-level signal.
- The presence of expected `mach-*` directories in `core-y` output and the availability of `multi_v7_lpae_defconfig` are additional validation points.
