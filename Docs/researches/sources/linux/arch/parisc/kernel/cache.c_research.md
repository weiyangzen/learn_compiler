# Research: sources/linux/arch/parisc/kernel/cache.c

## Purpose
Implements most PA-RISC cache and TLB management, including cache discovery, flush policy, alias handling, and the `cacheflush` syscall.

## Important APIs/Data Structures
Notable data structures include `pdc_cache_info`, `pdc_btlb_info`. Key callable interfaces are `flush_dcache_page_asm`, `purge_dcache_page_asm`, `flush_icache_page_asm`, `flush_data_cache_local`, `flush_instruction_cache_local`, `flush_kernel_dcache_page_addr`, `cache_flush_local_cpu`, `flush_cache_all_local`. Important macros/constants include `PTR_PAGE_ALIGN_DOWN`, `CONFIG_FLUSH_PAGE_ACCESSED`, `pfn_va`, `CAFL_STRIDE`, `FLUSH_THRESHOLD`, `FLUSH_TLB_THRESHOLD`.

## Control Flow
The file initializes cache descriptors with PDC firmware data, derives stride and threshold values, and then exposes a large family of flush helpers. Runtime paths choose between local, per-page, per-range, whole-cache, and whole-TLB operations based on cache presence, aliasing requirements, executable mappings, mapping size thresholds, and whether a user or kernel address can still be translated safely.

## Dependencies
Direct dependencies visible in the file include `linux/init.h`, `linux/kernel.h`, `linux/mm.h`, `linux/module.h`, `linux/seq_file.h`, `linux/pagemap.h`, `linux/sched.h`, `linux/sched/mm.h`, `linux/syscalls.h`, `linux/vmalloc.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file sits between PDC firmware discovery, assembly cache flush primitives, MM/VMA code, folio/page helpers, vmalloc/vmap management, and the userspace `cacheflush` syscall. Many generic MM hooks on PA-RISC resolve into the functions implemented here.

## Risks
The file manages coherence on hardware with aliasing and unusual TLB semantics, so the risk profile is high: stale translations, missed cache flushes, or over-aggressive fast paths can cause random data corruption, executable alias issues, or hard-to-reproduce faults.

## Test/Build Signals
Signals include cache and TLB timing messages during boot, `/proc` cache reporting via `show_cache_info()`, successful MM operations on executable and aliased mappings, and correct `cacheflush` syscall behavior from user space.
