# Research: sources/linux/arch/parisc/boot/compressed/vmlinux.lds.S

## Purpose
Custom linker script for the compressed PARISC boot image. It fixes the output format, architecture, entry point, and section layout used by the early loader.

## Important APIs/Data Structures
The file is intentionally thin and mostly acts as a forwarding shim or manifest rather than owning a large API surface.

## Control Flow
The script branches on `CONFIG_64BIT` to choose 32-bit or 64-bit ELF metadata, names `startup` as the entry symbol, and lays out text/data/BSS using generic vmlinux linker helpers plus locally generated size markers.

## Dependencies
Direct include dependencies: `asm-generic/vmlinux.lds.h`, `asm/page.h`, `sizes.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`.

## Integration Points
Consumed by the compressed boot makefile and paired closely with `head.S` and `sizes.h`.

## Risks
The startup assembly and decompressor assume this exact layout. Section placement or alignment mistakes usually manifest as immediate boot failure or corrupted relocation math.

## Test/Build Signals
Signals are a successful link, expected ELF header format, and symbol addresses matching the generated `sizes.h` values used elsewhere in the bootloader.
