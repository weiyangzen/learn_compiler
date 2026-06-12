# Research: sources/linux/arch/parisc/boot/compressed/misc.c

## Purpose
Main decompressor runtime for the compressed PARISC kernel image. It provides minimal libc-style helpers, early console output, ELF parsing, firmware-width negotiation, and dispatch into the selected decompression backend.

## Important APIs/Data Structures
Defined inline/local routines: `memmove`, `memset`, `memcpy`, `strlen`, `strchr`, `puts`, `putchar`, `error`, `print_num`, `printf`. Important macros/constants: `STATIC`, `memmove`, `memzero`, `malloc`, `free`, `ARTIFICIAL_LIMIT`.

## Control Flow
The file sets up tiny memory/string helpers, uses early `pdc_iodc_print` output for diagnostics, selects decompression support through `CONFIG_KERNEL_*` includes, parses the embedded ELF image to find loadable segments, flushes caches, and handles `initrd`/firmware-width details before jumping to the extracted kernel.

## Dependencies
Direct include dependencies: `linux/uaccess.h`, `linux/elf.h`, `linux/unaligned.h`, `asm/page.h`, `sizes.h`, `../../../../lib/decompress_inflate.c`, `../../../../lib/decompress_bunzip2.c`, `../../../../lib/decompress_unlz4.c`, `../../../../lib/decompress_unlzma.c`, `../../../../lib/decompress_unlzo.c`. Behavior/layout depends on config guards such as `CONFIG_KERNEL_GZIP`, `CONFIG_KERNEL_BZIP2`, `CONFIG_KERNEL_LZ4`, `CONFIG_KERNEL_LZMA`, `CONFIG_KERNEL_LZO`, `CONFIG_KERNEL_XZ`, `CONFIG_64BIT`, `CONFIG_BLK_DEV_INITRD`. The file also depends on generic decompressor library code.

## Integration Points
Bridges assembly startup code, generated `sizes.h`, the generic decompressor implementations under `lib/`, and PARISC firmware interfaces used before the full kernel is alive.

## Risks
Bootloader memory management is deliberately minimal, so offset/size mistakes can corrupt the decompressed image silently. ELF assumptions, cache maintenance, and firmware width transitions are all architecture-specific boot blockers.

## Test/Build Signals
Key signals are successful link against exactly one decompressor backend, correct `input_data` expansion during boot, and real boot logs showing early `puts`/`printf` output instead of premature aborts.
