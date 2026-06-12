# Research: sources/gcc/libgrust/rustc-lib/core/benches/char/methods.rs

## Purpose
Character-method microbenchmarks concentrating on `char::to_digit` across fixed and varying radices.

## Important APIs/Data Structures
Defines static sample arrays `CHARS` and `RADIX` and five `#[bench]` functions.

## Control Flow
Each benchmark iterates a cyclic stream of sample characters, applies `to_digit` for a chosen radix pattern, and reduces with `min()` to keep the work live.

## Dependencies
Depends on the unstable `test` crate and `char` methods from core.

## Integration Points
Integrates into the `char` benchmark module imported by `benches/lib.rs`.

## Risks
The workload is synthetic and heavily iterator-based, so results reflect both `to_digit` and iterator overhead.

## Test/Build Signals
Build signals are just the bench attributes; there are no explicit correctness assertions.
