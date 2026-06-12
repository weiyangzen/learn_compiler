# Research: sources/linux/arch/arm64/mm/cache.S

## Purpose
This file implements low-level ARM64 cache maintenance entrypoints for instruction-cache and data-cache cleaning, invalidation, and coherency operations.

## Important APIs/Data Structures
Public APIs include `caches_clean_inval_pou`, `caches_clean_inval_user_pou`, `icache_inval_pou`, `dcache_clean_inval_poc`, `dcache_clean_pou`, `dcache_inval_poc`, `dcache_inval_poc_nosync`, `dcache_clean_poc`, `dcache_clean_poc_nosync`, and `dcache_clean_pop`. The file heavily uses assembler macros like `dcache_by_line_op` and alternatives based on IDC, DIC, and DCPOP capabilities.

## Control Flow
Each entrypoint performs the required line-by-line cache maintenance over a `[start, end)` range, choosing barriers and instruction sequences based on CPU capabilities. Some routines allow deferred synchronization (`nosync`), while others guarantee visibility to PoU, PoC, or PoP before returning.

## Dependencies
It depends on ARM64 assembler, CPU feature, alternative patching, and uaccess support headers. Multiple C files in this subset call its exported symbols, including [`sources/linux/arch/arm64/lib/uaccess_flushcache.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/uaccess_flushcache.c), [`sources/linux/arch/arm64/mm/dma-mapping.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/dma-mapping.c), and [`sources/linux/arch/arm64/mm/flush.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/flush.c).

## Integration Points
This is the architecture cache-maintenance backend for MM, DMA, PMEM, and uaccess-flush operations. It is built through [`sources/linux/arch/arm64/mm/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/Makefile).

## Risks
The main risks are wrong barrier scopes, feature-patch mistakes, and user-fault fixup errors in the user-accessible cache-clean path. Cache maintenance bugs can manifest as stale instructions, DMA corruption, or persistence ordering failures.

## Test/Build Signals
Signals are correct assembly across capability combinations and runtime validation through executable-page synchronization, DMA handoff correctness, PMEM flush behavior, and user cache-maintenance fault handling.
