# Research: sources/linux/arch/alpha/include/asm/local.h

## Purpose
This header implements Alpha `local_t` operations, providing per-CPU or otherwise locality-scoped counters built on top of `atomic_long_t` plus Alpha LL/SC primitives.

## Important APIs/data structures
- `local_t` wrapping `atomic_long_t a`.
- Basic macros: `LOCAL_INIT`, `local_read`, `local_set`, `local_inc/dec/add/sub`, `local_xchg`.
- LL/SC-based helpers: `local_add_return`, `local_sub_return`.
- CAS helpers: `local_cmpxchg`, `local_try_cmpxchg`, `local_add_unless`, `local_inc_not_zero`.
- Derived predicates/results: `local_add_negative`, `local_dec_return`, `local_inc_return`, `local_sub_and_test`, `local_inc_and_test`, `local_dec_and_test`.
- Raw non-atomic forms: `__local_inc/dec/add/sub`.

## Control flow
`local_add_return()` and `local_sub_return()` execute Alpha LL/SC retry loops against `l->a.counter`. `local_add_unless()` repeatedly reads the current value, returns `false` if it matches the sentinel, and otherwise retries `local_try_cmpxchg()` until it succeeds.

## Dependencies
- `linux/percpu.h`, `linux/atomic.h`, and Alpha cmpxchg support.

## Integration points
- Used by generic local-counter abstractions and per-CPU code on Alpha.
- Reuses Alpha compare-exchange implementations from `cmpxchg.h`.

## Risks
- The raw `__local_*` macros bypass atomicity entirely and must be used only in tightly controlled contexts.
- Like other LL/SC primitives, contention can cause repeated retries.
- `local_try_cmpxchg` casts through `s64 *`, so type assumptions matter.

## Test/build signals
- Build signal is broad through any Alpha code using `local_t`.
- Runtime confidence comes from correct per-CPU/local counter behavior under concurrency.
