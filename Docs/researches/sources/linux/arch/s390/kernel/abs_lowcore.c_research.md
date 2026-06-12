# Research: sources/linux/arch/s390/kernel/abs_lowcore.c

## Purpose
This file manages mapping and unmapping of per-CPU lowcore pages into the absolute-lowcore virtual region on s390.

## Important APIs/data structures
The key exported routines are `abs_lowcore_map(int cpu, struct lowcore *lc, bool alloc)` and `abs_lowcore_unmap(int cpu)`. The file also exports the preserved boot-time base address `__abs_lowcore`.

## Control flow
`abs_lowcore_map()` computes the virtual slot for a CPU, walks `LC_PAGES`, and maps each physical page from the supplied `struct lowcore` with `__vmem_map_4k_page()`. If mapping fails and allocation was allowed, it rolls back already-created mappings page by page. `abs_lowcore_unmap()` performs the inverse linear walk and unmaps each page with `vmem_unmap_4k_page()`.

## Dependencies
The file depends on `<linux/pgtable.h>`, `asm/abs_lowcore.h`, and `asm/sections.h`, plus the s390 lowcore model and the vmem page-mapping helpers.

## Integration points
It integrates with CPU bring-up, lowcore relocation, and control-register code that expects an absolute-lowcore save area to exist at a predictable address range for each CPU.

## Risks
This is low-level MM code that runs close to CPU bring-up. The `alloc` flag matters because rollback may sleep, so callers from atomic context rely on the no-allocation path not trying to tear mappings down. Any off-by-one in `LC_PAGES` handling or address arithmetic would corrupt per-CPU lowcore access.

## Test/build signals
There are no local tests. Correctness is reflected in successful boot/CPU online flows and in later consumers being able to read and update the absolute lowcore save areas.
