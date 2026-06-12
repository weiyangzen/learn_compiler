# Research: sources/linux/arch/arm64/lib/uaccess_flushcache.c

## Purpose
This file implements user-copy helpers that also clean destination cache lines to the point of persistence/point of coherency expectations required by the architecture configuration.

## Important APIs/Data Structures
The APIs are exported `memcpy_flushcache()` and `__copy_user_flushcache()`. Both use `dcache_clean_pop()` after writing the destination buffer, and the user-copy variant returns a residual byte count from `raw_copy_from_user()`.

## Control Flow
`memcpy_flushcache()` performs a normal `memcpy()` and then cleans the written range. `__copy_user_flushcache()` calls `raw_copy_from_user()`, computes the successfully written subrange as `n - rc`, and cleans only that portion.

## Dependencies
It depends on `linux/uaccess.h`, memory barrier/cacheflush interfaces, and the cache maintenance symbol exported by [`sources/linux/arch/arm64/mm/cache.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/cache.S). Build inclusion is conditional in [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This file sits between generic copy helpers and ARM64 cache maintenance, and is only present when `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE` is enabled. It also depends on the regular `memcpy` and user-copy primitives from this same lib directory.

## Risks
The main risk is cleaning the wrong byte range after a partial user-copy fault. The comment also assumes the destination is cacheable memory; if that assumption is violated the ordering model could be wrong.

## Test/Build Signals
Signals are successful linkage against `dcache_clean_pop` and runtime checks that flushed regions persist correctly while partial user-copy faults do not over-clean unwritten bytes.
