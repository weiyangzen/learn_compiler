# Research: sources/linux/arch/powerpc/boot/Makefile

## Purpose
This file is the core build script for the PowerPC boot wrapper. It compiles the small standalone loader/runtime, copies selected kernel-side sources into the wrapper build, builds host utilities, and defines the image-packaging targets for zImage/uImage/treeImage/cuImage families.

## Important APIs / Data Structures
Important variables include `BOOTCC`, `BOOTTARGETFLAGS`, `BOOTCFLAGS`, `src-wlib-y`, `src-plat-y`, `image-y`, and the pattern rules for `zImage`, `dtbImage`, `uImage`, `cuImage`, `simpleImage`, and `treeImage`. Host tools `addnote`, `hack-coff`, and `mktree` plus the `wrapper` script are central integration points.

## Control Flow
The Makefile first configures a 32-bit or 64-bit wrapper toolchain, then enumerates wrapper-runtime and platform sources based on Kconfig symbols, copies in zlib and libfdt sources when needed, compiles the wrapper library, and finally packages `vmlinux` into board-specific boot images. Later sections define install targets for wrapper binaries and DTS files.

## Dependencies
It depends on global build variables, boot-wrapper source files, `scripts/dtc/libfdt`, selected zlib-inflate sources, the `wrapper` script, and many platform Kconfig symbols such as `CONFIG_44x`, `CONFIG_PPC_8xx`, `CONFIG_PPC_82xx`, and `CONFIG_FSL_SOC_BOOKE`.

## Integration Points
This file is the build nexus for all files in the `arch/powerpc/boot` subset. It decides which board wrappers are compiled, which host tools are built, and which boot image formats are exposed to users and defconfigs.

## Risks
Because it mixes copied sources, host tools, target objects, and multiple image formats, dependency mistakes can cause stale copies, missing wrapper sources, or silently wrong image packaging. Toolchain flag mismatches are especially risky for the standalone boot runtime.

## Test / Build Signals
Successful `make zImage`, `uImage`, `cuImage.<board>`, and `treeImage.<board>` builds are the main signals. Presence of host tools, generated DTBs, and installed wrapper artifacts also validates this Makefile.
