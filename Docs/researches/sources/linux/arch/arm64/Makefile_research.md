# Research: sources/linux/arch/arm64/Makefile

## Purpose
This is the architecture-wide Kbuild fragment for `arch/arm64`. It sets the compiler, assembler, linker, Rust, image, and preparation rules that make a single arm64 kernel tree buildable across multiple toolchains, endianness modes, and optional hardening features.

## Important APIs/Data Structures
Important interfaces are Kbuild variables such as `LDFLAGS_vmlinux`, `KBUILD_CFLAGS`, `KBUILD_AFLAGS`, `KBUILD_RUSTFLAGS`, `KBUILD_IMAGE`, and `BOOT_TARGETS`. It also defines conditional build-time probes like `cc_has_k_constraint`, phony targets such as `Image`, `vmlinuz.efi`, and `image.fit`, and preparation hooks including `stack_protector_prepare` and `vdso_prepare`. The file's data model is the set of Kconfig-driven feature switches (`CONFIG_RELOCATABLE`, `CONFIG_ARM64_BTI_KERNEL`, `CONFIG_CPU_BIG_ENDIAN`, `CONFIG_EFI_ZBOOT`, and others) that rewrite the architecture build contract.

## Control Flow
The top-level kernel Makefile includes this file early, after which the arm64-specific flags are accumulated in stages. Linker flags are adjusted for relocatable kernels and errata workarounds, compiler flags are tuned for ABI, unwind table policy, branch protection, shadow call stack, and endianness, and `prepare` gains extra prerequisites when stack canary offsets or VDSO objects must be generated after `prepare0`. The default image target resolves to either `arch/arm64/boot/Image.gz` or `arch/arm64/boot/vmlinuz.efi`, and user-invoked targets like `Image.%`, `image.fit`, or `install` dispatch back into `arch/arm64/boot`.

## Dependencies
It depends on the global Kbuild include stack, generated headers like `include/generated/asm-offsets.h`, binutils and compiler feature probes, the arm64 boot subtree, EFI stub libraries, and the arm64 VDSO build directories. Rust support depends on the detected `rustc` minimum version because the target triple and unwind flags change based on toolchain capability.

## Integration Points
This file is the integration point between arm64 architecture code and the generic kernel build system. Every arm64 object inherits these flags, the boot image pipeline calls into `arch/arm64/boot/Makefile`, EFI builds consume the selected `KBUILD_IMAGE`, and VDSO plus tools generation feed headers and debug artifacts back into the broader kernel build. Downstream scripts also observe `UTS_MACHINE`, `DEFAULT_KBUILD_IMAGE`, and the exported boot targets.

## Risks
Small edits here have architecture-wide blast radius. Changing branch-protection, unwind, endianness, or relocatable-link flags can silently produce kernels that boot on fewer CPUs, fail with a specific toolchain, or generate incompatible debug and tracing metadata. The `prepare` ordering hacks for VDSO and stack protector support are especially fragile because they intentionally thread around circular dependencies.

## Test/Build Signals
Useful signals are whether `make ARCH=arm64 Image`, `make ARCH=arm64 vmlinuz.efi`, and `make ARCH=arm64 image.fit` reach the boot subtree successfully, whether `prepare` emits `vdso-offsets.h` and VDSO binaries, and whether toolchain probes select the expected flags in verbose builds. Failures usually appear as linker option rejections, unsupported compiler flags, or missing generated headers before any architecture code is compiled.
