# Research: sources/linux/arch/arm64/include/asm/cacheflush.h

## Purpose
Declares the arm64 cache-maintenance entry points and wraps a few higher-level operations such as instruction-cache flushing after code modification.

## Important APIs/Data Structures
- Functions and entry points: `flush_icache_range`, `icache_inval_all_pou`, `caches_clean_inval_pou`, `icache_inval_pou`, `dcache_clean_inval_poc`, `dcache_inval_poc`, `dcache_clean_poc`, `dcache_inval_poc_nosync`, ....
- Important macros/constants: `__ASM_CACHEFLUSH_H`, `PG_dcache_clean`, `flush_icache_range`, `copy_to_user_page`, `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE`, `flush_dcache_folio`.

## Control Flow
The important flow is `flush_icache_range()`: clean and invalidate to PoU, then synchronize other CPUs unless KGDB is already orchestrating the rendezvous. The rest of the header advertises externally implemented cache maintenance routines and page-cache helpers.

## Dependencies
- Direct header dependencies: `<linux/kgdb.h>`, `<linux/mm.h>`, `<asm-generic/cacheflush.h>`.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Connects architecture assembly in `arch/arm64/mm/cache.S` with VM, page-cache, and text-patching code.

## Risks
Instruction/data coherence bugs are notoriously nonlocal. Missing a sync step can leave one CPU executing stale instructions while another sees updated memory.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
