# Research: sources/linux/arch/riscv/boot/Makefile

## Purpose
This Makefile builds the boot-facing RISC-V kernel images: raw `Image`, compressed variants, the special `loader`/`loader.bin` path, XIP images, and the EFI zboot payload.

## Important APIs/data structures
Key variables are `OBJCOPYFLAGS_Image`, `OBJCOPYFLAGS_loader.bin`, `OBJCOPYFLAGS_xipImage`, `targets`, and the EFI zboot parameters `EFI_ZBOOT_PAYLOAD`, `EFI_ZBOOT_BFD_TARGET`, and `EFI_ZBOOT_MACH_TYPE`. It also defines explicit rules for `Image`, all compressed images, `loader.o`, `loader`, and `loader.bin`.

## Control flow
The build starts from `vmlinux`, uses `objcopy` to derive `Image`, then optionally compresses it or packages it into the loader binary. `loader.o` is rebuilt when `loader.S` or `Image` changes, then linked with `loader.lds`. EFI zboot support is pulled in through the shared libstub Makefile.

## Dependencies
It depends on the linked kernel image, standard compression helpers, `loader.S`, `loader.lds.S`, and the EFI libstub zboot Makefile.

## Integration points
`arch/riscv/Makefile` recurses into this directory for boot artifacts. Downstream firmware or installers consume the resulting `Image*`, `loader.bin`, `xipImage`, or `vmlinuz.efi`.

## Risks
This file sits at the boundary between `vmlinux` and bootloader-consumable artifacts, so incorrect objcopy or linker rules can produce images that look valid but do not boot. The `loader` path is especially sensitive because it packages the image as a binary payload inside a tiny assembly wrapper.

## Test/build signals
Signals include successful generation of all expected image formats, stable rebuilds when `Image` changes, and actual boot tests for compressed, loader-based, and EFI-zboot variants.
