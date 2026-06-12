# Research: sources/gcc/libgrust/rustc-lib/core/benches/any.rs

## Purpose
Single microbenchmark measuring `Any::downcast_ref` performance through a trait-object path.

## Important APIs/Data Structures
Uses `core::any::Any`, `test::Bencher`, and `black_box`.

## Control Flow
Each benchmark iteration builds a mutable `dyn Any`, black-boxes it, and checks that `downcast_ref::<isize>()` returns the expected reference.

## Dependencies
Depends on the unstable `test` crate and `core::any`.

## Integration Points
Integrates into the `corebenches` harness via `mod any;` in `benches/lib.rs`.

## Risks
The benchmark is narrowly scoped and allocates no data structures beyond a stack integer, so it measures dispatch overhead more than realistic mixed workloads.

## Test/Build Signals
Build signals are the `#[bench]` attribute and inclusion from the bench harness; no assertions beyond the equality check exist.
