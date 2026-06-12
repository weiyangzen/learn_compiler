# Research: sources/linux/tools/include/linux/atomic.h

## Purpose
Adds small higher-level atomic helpers on top of the selected architecture atomic implementation.

## Important APIs/data structures
Declaration `atomic_long_set`, aliases `atomic_cmpxchg_relaxed` and `atomic_cmpxchg_release` when missing, `atomic_try_cmpxchg`, and `atomic_inc_unless_negative`.

## Control flow
`atomic_try_cmpxchg` attempts a compare-exchange, updates the caller's old value on failure, and returns success. `atomic_inc_unless_negative` loops reading the value, stops if negative, otherwise retries compare-exchange until increment succeeds.

## Dependencies
Includes `asm/atomic.h` and relies on `atomic_t`, `atomic_read`, `atomic_cmpxchg`, `unlikely`, and `bool`.

## Integration points
Used by tools code needing kernel-like atomic control flows without directly handling compare-exchange loops.

## Risks
Relaxed and release aliases fall back to full `atomic_cmpxchg` semantics if architecture variants are absent. Progress depends on compare-exchange behavior under contention.

## Test/build signals
Concurrency unit tests should cover success, failure-old-value update, and negative-value rejection.
