# Research: sources/linux/arch/mips/boot/compressed/decompress.c

## Purpose
Contains the compressed-kernel runtime that unpacks the kernel image, manages the temporary boot heap, optionally copies an appended DTB, and then hands off to the uncompressed kernel.

## Important APIs/Data Structures
- Key functions: `error()`, `__stack_chk_fail()`, `decompress_kernel()`
- Notable macros/constants: `DISABLE_BRANCH_PROFILING`, `__NO_FORTIFY`, `STATIC`

## Control Flow
`decompress_kernel()` computes the zimage bounds, initializes `free_mem_ptr` and `free_mem_end_ptr`, prints progress through `puts()` / `puthex()`, calls `__decompress()` using the selected compression backend, optionally copies an appended raw DTB to the aligned post-image location, and finally announces the jump into the kernel. Fatal errors funnel through `error()` and stack-protector failures go through `__stack_chk_fail()`.

## Dependencies
- Headers: `<linux/types.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/libfdt.h>`, `<asm/addrspace.h>`, `<linux/unaligned.h>`, `<asm-generic/vmlinux.lds.h>`, `"decompress.h"`, `"../../../../lib/decompress_inflate.c"`, `"../../../../lib/decompress_bunzip2.c"`, `"../../../../lib/decompress_unlz4.c"`, `"../../../../lib/decompress_unlzma.c"`
- Representative call dependencies: `error()` -> `puts()`; `__stack_chk_fail()` -> `error()`; `decompress_kernel()` -> `puts()`, `puthex()`, `__decompress()`, `IS_ENABLED()`, `fdt_magic()`, `fdt_totalsize()`

## Integration Points
Sits at the center of the compressed boot wrapper and depends on `decompress.h`, `head.S`, minimal string helpers, and debug/UART backends.

## Risks
- It trusts firmware- or flash-supplied metadata, so corrupt boot data can mis-size memory or mis-describe the board.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
