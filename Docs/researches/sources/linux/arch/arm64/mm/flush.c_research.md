# Research: sources/linux/arch/arm64/mm/flush.c

## Purpose
This file provides higher-level ARM64 cache and icache flush wrappers used by page modification, ptrace, PMEM, and executable mapping synchronization paths.

## Important APIs/Data Structures
Key APIs are `sync_icache_aliases()`, `copy_to_user_page()`, `__sync_icache_dcache()`, `flush_dcache_folio()`, `flush_dcache_page()`, `arch_wb_cache_pmem()`, and `arch_invalidate_pmem()`. The notable data item is the `PG_dcache_clean` folio flag, which tracks whether a folio still needs cache maintenance before user mapping.

## Control Flow
Instruction-cache synchronization chooses either aliasing-cache handling with full icache invalidation or a simpler `caches_clean_inval_pou()` path. Page-copy helpers flush data caches after writing another process's page. `__sync_icache_dcache()` flushes only when the target PTE is executable and not already marked clean, and PMEM helpers add ordering plus PoP/PoC cache maintenance for persistence semantics.

## Dependencies
It depends on cacheflush and TLB support, plus the assembly cache-maintenance entrypoints from [`sources/linux/arch/arm64/mm/cache.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/cache.S). It is built through [`sources/linux/arch/arm64/mm/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/Makefile).

## Integration Points
This file is the MM-level consumer-facing layer over raw cache operations. It integrates with page copy/write paths, executable mapping setup, ptrace, and optional PMEM support.

## Risks
The main risks are under-flushing executable data, over-trusting `PG_dcache_clean`, or missing ordering around persistent memory writes. Such bugs often appear as stale instruction execution or persistent-media inconsistency rather than immediate crashes.

## Test/Build Signals
Signals are correct execution of freshly written code pages, proper folio dirty/clean transitions, and correct PMEM flush behavior when `CONFIG_ARCH_HAS_PMEM_API` is enabled.
