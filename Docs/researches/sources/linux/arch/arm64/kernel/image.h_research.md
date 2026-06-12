# Research: sources/linux/arch/arm64/kernel/image.h

## Purpose
Provides linker-script macros for constructing the arm64 Linux Image header fields with the correct little-endian encoding even for big-endian kernels and PIE/KASLR builds.

## Important APIs/Data Structures
Key macros are `DATA_LE32`, `DEFINE_IMAGE_LE64`, `__HEAD_FLAG(...)`, `__HEAD_FLAGS`, and `HEAD_SYMBOLS`. The file computes the encoded kernel size and header flags emitted by `head.S`.

## Control Flow
There is no runtime flow. The macros split 64-bit values into endian-correct 32-bit halves because the linker cannot rely on runtime-fixed ABS64 relocations when PIE is in effect.

## Dependencies
Consumed only from linker-script context and includes the UAPI-style image flag definitions from `<asm/image.h>`. It is sensitive to `CONFIG_CPU_BIG_ENDIAN` and the configured page size.

## Integration Points
Used by the boot image header in `head.S`/`vmlinux.lds.S`, so bootloaders and EFI loaders parse the values produced here.

## Risks
If these macros encode the size or flags incorrectly, bootloaders can misinterpret the kernel image format or memory requirements. The PIE note in the comment is important because the ordinary relocation model is not valid for KASLR-linked images.

## Test/Build Signals
The build signal is the `LINKER_SCRIPT` guard and the generated `_kernel_size_le` / `_kernel_flags_le` symbols consumed by the boot header.
