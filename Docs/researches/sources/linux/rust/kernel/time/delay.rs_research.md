# Research: sources/linux/rust/kernel/time/delay.rs

## Purpose
This file provides Rust wrappers around kernel delay and sleep functions: flexible sleeping through `fsleep` and busy-waiting through `udelay`.

## Important APIs/data structures
`fsleep(delta: Delta)` sleeps for at least the requested duration in nonatomic context. `udelay(delta: Delta)` busy-waits for at least the requested duration. Both accept the crate `Delta` type and convert to rounded-up microseconds.

## Control flow
`fsleep` clamps out-of-range values to `i32::MAX` microseconds, then calls `bindings::fsleep`. `udelay` debug-asserts that the duration is nonnegative and no larger than `MAX_UDELAY_MS`, clamps in release behavior, then calls `bindings::udelay`.

## Dependencies
The file depends on `time::Delta`, prelude FFI types, `bindings::fsleep`, `bindings::udelay`, and `bindings::MAX_UDELAY_MS`.

## Integration points
Any Rust kernel code with a `Delta` can use these functions for sleeps or delays. They complement the hrtimer APIs, which schedule callbacks rather than blocking the current context.

## Risks
`fsleep` can only be used in nonatomic contexts. `udelay` burns CPU and should remain bounded; out-of-range use is documented as erroneous behavior even though the wrapper clamps to avoid worse C-side overflow. Negative deltas are not meaningful for either API.

## Test/build signals
Build requires delay bindings and `Delta::as_micros_ceil`. Tests should verify clamping boundaries and rounded-up microsecond conversion; runtime tests must respect kernel context constraints.
