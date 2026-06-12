# Research: sources/linux/arch/mips/mm/c-r3k.c

## Purpose
This file implements the cache backend for early R2000/R3000-class MIPS processors.

## Important APIs/Data Structures
Important entry points are `r3k_cache_size()`, `r3k_cache_lsize()`, `r3k_cache_init()`, and the local flush helpers for I-cache, D-cache, cache pages, and DMA writeback/invalidate. The key state is the probed `icache_size`, `dcache_size`, `icache_lsize`, and `dcache_lsize` globals.

## Control Flow
The backend probes cache size and line size by temporarily isolating cache space with CP0 status bits, touching KSEG0, and inferring wraparound behavior. Flush paths similarly isolate cache space, sweep through KSEG0 in fixed strides, and only flush a user page if the target MM has a valid context and present PTE. Initialization wires the r3k routines into the global cache-operation table and synthesizes page clear/copy handlers.

## Dependencies
It depends on CP0 status manipulation, KSEG address conventions, the generic cache-operation function pointers, and page-table helpers used to decide whether a page can be resident in cache. Visible compile-time dependencies include `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/smp.h>`, `<linux/mm.h>`, `<asm/page.h>`, `<asm/mmu_context.h>`, `<asm/isadep.h>`, `<asm/io.h>`, ....

## Integration Points
This backend is selected by `CONFIG_CPU_R3000`, installed through `cpu_cache_init()` in `cache.c`, and shares the `build_clear_page()` / `build_copy_page()` code-generation path with newer cache backends.

## Risks
The risk is that almost everything here depends on low-level CP0 status semantics and assumptions about KSEG0/cache isolation that only hold on these older cores. The backend also leaves some hooks empty or unimplemented, and `r3k_flush_kernel_vmap_range()` is a hard `BUG()`.

## Test/Build Signals
Build signals are successful selection through `arch/mips/mm/Makefile` and clean linkage against the generic cache tables. Runtime signals are sane cache-size boot logs and correct I/D cache behavior on R3k-class systems, especially around executable mappings and DMA.
