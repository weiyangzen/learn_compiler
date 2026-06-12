# Research: sources/linux/include/linux/prefetch.h

## Purpose
Provides generic cache prefetch helpers that compile across architectures while letting architecture headers override the actual prefetch primitives.

## Important APIs/Data Structures
The main APIs are `prefetch(x)`, `prefetchw(x)`, `PREFETCH_STRIDE`, `prefetch_range()`, and `prefetch_page_address()`. It forward-declares `struct page` and otherwise relies on architecture cache and processor definitions.

## Control Flow
Architecture-provided `ARCH_HAS_PREFETCH` and `ARCH_HAS_PREFETCHW` decide whether the generic `__builtin_prefetch()` fallback is used. `prefetch_range()` walks from `addr` to `addr + len` in `PREFETCH_STRIDE` increments only when an architecture prefetch exists.

## Dependencies
Includes `linux/types.h`, `asm/processor.h`, and `asm/cache.h`; it depends on `L1_CACHE_BYTES` for the default stride.

## Integration Points
Generic memory-management and hot-path code include this header to hint future reads or writes without binding to a CPU-specific instruction.

## Risks
Prefetch is only a performance hint; callers must not rely on ordering, fault behavior beyond the documented safe prefetch contract, or actual cache residency. Pointer arithmetic on very large ranges is caller-sensitive.

## Test/Build Signals
Build coverage comes from architecture builds with and without `ARCH_HAS_PREFETCH`, `ARCH_HAS_PREFETCHW`, `WANT_PAGE_VIRTUAL`, and `HASHED_PAGE_VIRTUAL`.
