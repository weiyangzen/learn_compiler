# Research: sources/linux/arch/loongarch/include/asm/cacheflush.h

## Purpose
Defines the LoongArch-side contract for cache maintenance interfaces. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: flush_icache_all, flush_icache_range, flush_icache_user_range, flush_cache_all, flush_cache_mm, flush_cache_dup_mm, flush_cache_range, flush_cache_page, flush_cache_vmap, flush_cache_vunmap
- functions/hooks: cache_present, cache_private, cache_inclusive, cpu_last_level_cache_line_size, local_flush_icache_all, local_flush_icache_range, __flush_cache_all, cache_op

## Control Flow
Most cache-flush entry points collapse to no-ops for structures the architecture does not need to walk, while instruction-cache flushes funnel through local helpers and `cache_op()` iterates over each cache leaf with explicit `cacop` operations.

## Dependencies
- includes: <linux/mm.h>, <asm/cpu-info.h>, <asm/cacheops.h>, <asm-generic/cacheflush.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
