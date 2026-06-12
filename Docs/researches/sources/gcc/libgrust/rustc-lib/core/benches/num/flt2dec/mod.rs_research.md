# Research: sources/gcc/libgrust/rustc-lib/core/benches/num/flt2dec/mod.rs

## Purpose
Shared helpers and top-level shortest-format benchmarks for float-to-decimal formatting in the vendored `core` implementation.

## Important APIs/Data Structures
Defines nested `strategy` modules, reexports decoder traits from `core::num::flt2dec`, provides `decode_finite`, and benchmarks formatting through `write!` for small and large finite `f64` values.

## Control Flow
Control flow decodes floats into `Decoded` representations for helper use, while top-level benches clear a reusable `Vec<u8>` and format either `3.1415926f64` or `f64::MAX` repeatedly.

## Dependencies
Depends on the unstable internal `core::num::flt2dec` APIs, `std::io::Write`, `Vec`, and the unstable `test` crate.

## Integration Points
Integrates as the common context for strategy-specific Dragon and Grisu benchmarks under the numeric bench suite.

## Risks
Because this code uses unstable internal formatting machinery, refactors in `flt2dec` internals can easily invalidate benchmark setup or interpretation.

## Test/Build Signals
Build signals are the enabled strategy submodules and the `#[bench]` functions that exercise user-visible formatting paths.
