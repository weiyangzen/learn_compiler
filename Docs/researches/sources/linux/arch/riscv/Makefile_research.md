# Research: sources/linux/arch/riscv/Makefile

## Purpose
This is the main architecture Makefile for RISC-V. It defines ABI/model-specific compiler and linker flags, ISA string construction, special preparation rules, boot-image targets, and install/help behavior.

## Important APIs/data structures
Important variables include `LDFLAGS_vmlinux`, `KBUILD_CFLAGS`, `KBUILD_AFLAGS`, `KBUILD_LDFLAGS`, `KBUILD_RUSTFLAGS`, `KBUILD_BASE_ISA`, `KBUILD_IMAGE`, and `BOOT_TARGETS`. It computes the `-march` string from Kconfig symbols, sets ABI and ELF formats from `CONFIG_ARCH_RV32I`/`CONFIG_ARCH_RV64I`, and conditionally enables PIE/relocatable/ftrace/LTO workarounds.

## Control flow
Build-time conditionals branch on configuration symbols to set flags, prepare VDSO artifacts, choose the default boot image, and define convenience targets such as `rv32_randconfig`, `rv64_randconfig`, and `rv32_defconfig`. The `all` target resolves to the chosen `KBUILD_IMAGE`, and boot artifacts are produced by recursively invoking `arch/riscv/boot`.

## Dependencies
The file depends on many Kconfig symbols, standard top-level kernel build rules, the boot Makefile, VDSO sub-builds, and the EFI stub zboot include.

## Integration points
Every RISC-V C, assembly, Rust, and boot build consumes the flags defined here. Boot compression, loader generation, module ABI, and post-build install behavior all depend on this file.

## Risks
ISA-string construction is the highest-risk area: a bad `-march` can compile instructions the toolchain or CPU cannot support. The file also contains delicate workarounds for LTO, patchable function entry, stack protector TLS, and relocatable kernels, so small edits can have cross-cutting effects.

## Test/build signals
Key signals are successful RV32 and RV64 builds, correct output image selection, clean VDSO preparation, and matching linker/assembler behavior for relocatable, compressed, and EFI-zboot builds.
