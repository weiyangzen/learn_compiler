# Research: sources/gcc/libgrust/rustc-lib/core/benches/num/flt2dec/strategy/dragon.rs

## Purpose
Benchmarks for the Dragon float-to-decimal strategy using both shortest and exact formatting with different output buffer sizes.

## Important APIs/Data Structures
Uses `core::num::flt2dec::strategy::dragon::*`, `decode_finite` from the parent module, `MaybeUninit`, and `MAX_SIG_DIGITS`.

## Control Flow
Each benchmark pre-decodes either a small float or `f64::MAX`, allocates a fixed uninitialized buffer, then repeatedly calls `format_shortest` or `format_exact` with varying capacities including a large “infinite” style buffer.

## Dependencies
Depends on the unstable Dragon strategy internals and the unstable test harness.

## Integration Points
Integrates as one half of the strategy comparison for `flt2dec` performance analysis.

## Risks
The benchmarks focus on raw algorithm cost rather than end-to-end formatting, and they rely on unsafe-ish `MaybeUninit` buffer discipline staying correct in the underlying APIs.

## Test/Build Signals
Build signals are the multiple `#[bench]` cases spanning shortest and exact modes.
