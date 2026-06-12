# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/random.rs

## Purpose
This file performs equivalence testing between the optimized Grisu formatter and Dragon fallback implementations. Rather than checking one golden output at a time, it samples or exhausts large sets of finite floats and asserts that both algorithms agree whenever the optimized path claims success.

## Important APIs and Data Structures
The central helpers are `iterate`, `f32_random_equivalence_test`, `f64_random_equivalence_test`, and `f32_exhaustive_equivalence_test`. They compare `format_shortest_opt` / `format_exact_opt` from Grisu against Dragon fallbacks. `Decoded` values are produced with `decode` and normalized by `decode_finite`. Buffers are temporary `[MaybeUninit<u8>; 1024]` arrays. Random generation uses `rand::{StdRng, Uniform, SeedableRng}`.

## Control Flow
`iterate` drives the core comparison loop: generate a decoded value, run the optimized formatter, optionally skip if it returns `None`, run the fallback formatter, compare byte slices and decimal exponents, print progress, and count ignored/passed/failed cases. The public helpers specialize that loop for random `f32`, random `f64`, or exhaustive positive finite `f32` values. The tests then wire these helpers into shortest-format and exact-format comparisons, with expensive exhaustive or very-large-random runs marked `#[ignore]`.

## Dependencies
The file depends on the parent flt2dec module for `decode_finite` semantics, on `core::num::flt2dec` decoder/types, and on the external `rand` crate for random sampling.

## Integration Points
This module is declared from [`flt2dec/mod.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/mod.rs). It directly compares the strategy APIs implemented in the sibling Dragon and Grisu modules.

## Risks
Runtime cost is the main risk: exhaustive `f32` coverage is intentionally expensive, and the `f64` hard-random run is even more so. The use of entropy means random runs are not reproducible by seed here. Emscripten is skipped because the RNG path pulls in `i128` support that the target historically lacks.

## Test/Build Signals
Signals include ordinary random-equivalence tests, two ignored heavy tests, and diagnostic `println!` progress output for long runs. Passing results strongly suggest the optimized Grisu path matches Dragon wherever it claims to produce an answer.
