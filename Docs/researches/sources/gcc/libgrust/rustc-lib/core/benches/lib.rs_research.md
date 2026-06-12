# Research: sources/gcc/libgrust/rustc-lib/core/benches/lib.rs

## Purpose
Top-level benchmark harness for the vendored `core` crate, enabling unstable features, wiring submodules, and generating many numeric parsing benches via macros.

## Important APIs/Data Structures
Enables `#![feature(flt2dec)]` and `#![feature(test)]`, imports `extern crate test`, declares all bench modules, defines `ASCII_NUMBERS`, and provides the `from_str_bench!` and `from_str_radix_bench!` macros.

## Control Flow
The harness compiles all child modules, then macro expansion creates a family of integer parsing benches over many integer types and radices using repeated iteration over `ASCII_NUMBERS`.

## Dependencies
Depends on the unstable test crate, child bench modules, and standard `FromStr` parsing APIs.

## Integration Points
Integrates the entire benchmark tree into the explicit `corebenches` target declared in `Cargo.toml`.

## Risks
Feature gating and module wiring must match the toolchain and child module layout; stale module declarations or unstable-feature mismatches can break the whole bench target.

## Test/Build Signals
Build signals are explicit feature flags, module declarations, and generated benches for numeric parsing.
