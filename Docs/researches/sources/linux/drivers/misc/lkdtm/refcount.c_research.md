# Research: sources/linux/drivers/misc/lkdtm/refcount.c

## Purpose
This LKDTM category validates `refcount_t` hardening semantics for overflow, underflow, zero transitions, saturation, and performance comparison against `atomic_t`.

## Important APIs/Data Structures
The file uses `refcount_t`, `REFCOUNT_INIT()`, `REFCOUNT_MAX`, `REFCOUNT_SATURATED`, and operations such as `refcount_inc()`, `refcount_add()`, `refcount_dec()`, `refcount_dec_and_test()`, `refcount_sub_and_test()`, and not-zero variants. Helper checks classify final values as saturated, pinned, reset, or corrupted.

## Control Flow
Each crashtype initializes a counter at a boundary condition, performs one safe operation when useful, then performs a bad operation. The result is inspected by `overflow_check()`, `check_zero()`, `check_negative()`, `check_from_zero()`, or `check_saturated()`. Timing tests run large increment/decrement loops for `atomic_t` and `refcount_t`.

## Dependencies
It depends on the kernel refcount implementation and LKDTM dispatch. It does not allocate external resources or require category init/exit.

## Integration Points
`refcount_crashtypes` is exported to LKDTM core. The timing test comment documents using `perf stat` against the LKDTM `DIRECT` file.

## Risks
These tests intentionally hit cases that should warn or saturate. Architectures or configs with differing refcount hardening may log warnings rather than crash. The timing tests are CPU-intensive because they loop up to `INT_MAX`.

## Test/Build Signals
Correct hardening is indicated by saturation, zero pinning, or warnings matching the boundary case. Logs beginning with `Fail:` indicate wraparound or unexpected counter movement.
