# Research: sources/linux/drivers/md/dm-vdo/cpu.h

## Purpose

This header provides small CPU cache prefetch helpers for UDS/VDO code. It wraps compiler builtins so callers can request read or write prefetches for one address or a range without open-coding cache-line iteration.

## Important APIs/Data Structures

- `uds_prefetch_address(const void *address, bool for_write)` emits `__builtin_prefetch()` when `for_write` is known as a compile-time constant.
- `uds_prefetch_range(const void *start, unsigned int size, bool for_write)` computes the affected L1 cache lines and prefetches each line in the range.
- No persistent data structures are defined; the header is entirely inline helper code.

## Control Flow

- `uds_prefetch_address()` first checks `__builtin_constant_p(for_write)`. If optimization or call shape prevents the compiler from seeing a constant, it emits no prefetch.
- For constant `for_write`, it calls `__builtin_prefetch(address, true)` for write intent or `__builtin_prefetch(address, false)` for read intent.
- `uds_prefetch_range()` converts `start` to a byte pointer, accounts for cache-line misalignment, calculates how many `L1_CACHE_BYTES` lines are touched, and calls `uds_prefetch_address()` once per line.

## Dependencies

- Includes `<linux/cache.h>` for `L1_CACHE_BYTES`.
- Uses compiler builtins `__builtin_constant_p` and `__builtin_prefetch`.
- Relies on standard integer/pointer types visible in kernel headers.

## Integration Points

- This header can be included by performance-sensitive hashing, indexing, or metadata-walk code that wants to hide memory latency.
- It is independent of VDO completion, bio, block-map, or data-vio state, so it can be used from any thread context where speculative prefetching is harmless.
- The helper accepts addresses that may be invalid for normal dereference because prefetch instructions are advisory; callers still must not rely on prefetch for validation.

## Risks

- Prefetch is a performance hint, not correctness logic. Code must behave identically if the compiler emits no instruction.
- `for_write` must be compile-time constant for this wrapper to do anything. Passing a runtime variable silently disables prefetch.
- Excessive range prefetching can waste cache bandwidth or evict useful data.
- The cache-line count formula intentionally includes possible extra lines due to alignment; callers should avoid very large ranges unless that is deliberate.

## Test/Build Signals

- Build signal: successful compilation depends on kernel cache-line definitions and compiler support for the builtins.
- Runtime signal: there are no direct functional signals because behavior is advisory.
- Performance signal: profiling cache-miss-heavy loops is the only meaningful way to validate a beneficial effect.
- Failure signal: functional regressions after introducing these helpers usually indicate the caller accidentally depended on prefetch side effects, which this API does not provide.
