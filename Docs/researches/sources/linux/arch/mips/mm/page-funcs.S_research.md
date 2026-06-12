# Research: sources/linux/arch/mips/mm/page-funcs.S

## Purpose
This assembly file provides placeholder instruction slots and exported boundaries for the runtime-generated `clear_page` and `copy_page` implementations.

## Important APIs/Data Structures
Important symbols are `__clear_page_start`, `__clear_page_end`, `__copy_page_start`, `__copy_page_end`, and the exported function entry points `clear_page` / `copy_page` or their CPU-suffixed variants when SiByte DMA pageops are enabled.

## Control Flow
The functions initially contain self-looping dummy jumps followed by reserved space. At boot, `page.c`'s micro-assembler writes real instructions into those slots based on cache line size, register width, prefetch support, and CPU errata constraints, using the exported start/end symbols as its patching bounds.

## Dependencies
It depends on the page-operation code generator in `page.c` and on the symbol naming convention expected by the rest of the MM code. Visible compile-time dependencies include `<linux/export.h>`, `<asm/asm.h>`, `<asm/regdef.h>`.

## Integration Points
This file is tightly coupled to `page.c`, which treats the reserved spaces here as writable templates for synthesized page clear/copy code.

## Risks
The key risk is size budgeting. The reserved spaces must be large enough for every generated variant that `page.c` may emit; otherwise the generator would overrun the template and corrupt adjacent text. Correct symbol export and alignment are also essential because the generator patches by address.

## Test/Build Signals
Build signals are successful assembly and export of the placeholder symbols. Runtime signals are the debug logs from `page.c` showing synthesized handlers that fit within the reserved bounds.
