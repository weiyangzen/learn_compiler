# Research: sources/gcc/libgrust/rustc-lib/core/benches/num/dec2flt/mod.rs

## Purpose
Floating-point parsing microbenchmarks targeting decimal-to-float conversion across representative easy and hard inputs.

## Important APIs/Data Structures
Defines several `#[bench]` functions that parse constant strings into `f64`.

## Control Flow
Each bench repeatedly calls `str::parse::<f64>()` on a chosen literal such as `0.0`, huge integers, long decimals, exponent-heavy forms, or extreme normal and subnormal values.

## Dependencies
Depends on the unstable `test` crate and the standard float parser exposed through `str::parse`.

## Integration Points
Integrates as the decimal-to-float half of the numeric benchmark suite imported through the top-level harness.

## Risks
The cases are curated rather than exhaustive, so they are best for regression spotting on specific parser paths rather than broad workload modeling.

## Test/Build Signals
Build signals are the explicit `#[bench]` functions and the range of corner-case literals.
