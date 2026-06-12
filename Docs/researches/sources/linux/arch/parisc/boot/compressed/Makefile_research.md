# Research: sources/linux/arch/parisc/boot/compressed/Makefile

## Purpose
Build recipe for the self-extracting PARISC bootloader image. It links the decompressor runtime, synthesizes `sizes.h`, emits a flat binary, and applies the selected compression backend.

## Important APIs/Data Structures
Key build variables: `OBJECTS`, `targets`, `targets`, `targets`, `KBUILD_CFLAGS`, `KBUILD_CFLAGS`, `KBUILD_CFLAGS`, `KBUILD_CFLAGS`. Key targets/rules: `OBJECTS`, `targets`, `KBUILD_CFLAGS`, `LDFLAGS_vmlinux`, `$(obj)/vmlinux`, `sed-sizes`, `$(obj)/sizes.h`, `$(obj)/head.o`. Config guards visible in the file: `CONFIG_64BIT`, `CONFIG_KERNEL_GZIP`, `CONFIG_KERNEL_BZIP2`, `CONFIG_KERNEL_LZ4`, `CONFIG_KERNEL_LZMA`, `CONFIG_KERNEL_LZO`, `CONFIG_KERNEL_XZ`.

## Control Flow
Build order is explicit: compile `head.o`, `real2.o`, `firmware.o`, `misc.o`, `piggy.o`; link them with a custom linker script into `vmlinux`; derive `sizes.h` from symbols; `objcopy` to `vmlinux.bin`; then run exactly one compressor based on `CONFIG_KERNEL_*` suffix selection.

## Dependencies
Behavior/layout depends on config guards such as `CONFIG_64BIT`, `CONFIG_KERNEL_GZIP`, `CONFIG_KERNEL_BZIP2`, `CONFIG_KERNEL_LZ4`, `CONFIG_KERNEL_LZMA`, `CONFIG_KERNEL_LZO`, `CONFIG_KERNEL_XZ`. Build-time dependencies come through kbuild variables and inherited toolchain settings, including `OBJECTS`, `targets`, `targets`, `targets`, `KBUILD_CFLAGS`, `KBUILD_CFLAGS`, `KBUILD_CFLAGS`, `KBUILD_CFLAGS`.

## Integration Points
Consumes symbols from the parent `vmlinux`, includes runtime code from `misc.c`, and produces artifacts consumed by `arch/parisc/boot/Makefile`.

## Risks
The generated `sizes.h` contract is fragile because several assembly and C sources hard-code symbol-derived layout. Compression suffix selection must match the decompressor code compiled into `misc.c`, otherwise the bootloader links but cannot unpack the payload.

## Test/Build Signals
Build signals are presence of `sizes.h`, successful link of the custom `vmlinux`, and generation of the config-selected `vmlinux.bin.<algo>` output.
