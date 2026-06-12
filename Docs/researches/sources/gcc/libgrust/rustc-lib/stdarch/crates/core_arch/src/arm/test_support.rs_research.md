# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/arm/test_support.rs

## Purpose
This file provides reusable test scaffolding for ARM SIMD intrinsics. Instead of writing one-off assertions for every vector function, it centralizes scalar sample sets, lane-filling helpers, bit-pattern casts, and generated harness functions that compare vector intrinsic results against scalar reference logic.

## Important APIs/Data Structures
- Sample-value macros `V_u8!`, `V_u16!`, `V_u32!`, `V_u64!`, `V_i8!`, `V_i16!`, `V_i32!`, `V_i64!`, and `V_f32!` define representative test domains, including edge-like values such as sign bits, all-ones patterns, infinities, and `NaN`.
- `to64!` and `to128!` generate closures that transmute vector values into integer bit patterns for equality comparisons.
- `pub(crate) fn test<T, U, V, W, X>(...)` is the generic execution engine:
  - `fill1` converts scalar input into the vector input type.
  - `fill2` converts scalar expected output into the intrinsic output type.
  - `cast` converts outputs to a comparable scalar representation.
  - `test_fun` is the intrinsic under test.
  - `verify_fun` is the scalar reference implementation.
- `gen_fill_fn!` emits `fill_*` and `fillq_*` helpers that broadcast a scalar across a vector lane layout by transmuting repeated arrays.
- `gen_test_fn!` emits typed harness functions such as `test_ari_s8`, `test_cmp_u32`, `testq_ari_f32`, and many others for each width/sign/vector-size combination.

## Control Flow
- The generic `test` function creates a zipped iterator over the sample list and, for each pair:
  - Broadcasts the inputs into vectors.
  - Calls the intrinsic under test and the scalar verifier.
  - Converts both results into comparable bit-pattern forms.
  - Asserts exact equality, printing detailed diagnostics on mismatch.
- The majority of the file is macro expansion input:
  - `gen_fill_fn!` declares the broadcast constructors.
  - `gen_test_fn!` specializes the generic engine for arithmetic, bitwise, comparison, and floating-point vector families.
- The file itself does not register tests with the harness; it exports helpers consumed by other test modules, primarily `arm/neon/mod.rs`.

## Dependencies
- Imports vector types from `crate::core_arch::{arm::*, simd::*}`.
- Uses standard-library test-time facilities including `Vec` and `mem::transmute`.
- Depends on the concrete vector type layout defined elsewhere in the ARM SIMD modules.

## Integration Points
- The `arm/neon/mod.rs` test module calls helpers like `test_ari_s8` and `testq_ari_u32` to validate many intrinsic wrappers with a small amount of handwritten glue.
- Because `fill_*` helpers produce architecture-specific vector wrapper types, this file sits between scalar reference code and the architecture module under test.
- The bit-cast comparison strategy is especially important for floating-point vectors, where direct scalar equality would be awkward for `NaN`-containing cases.

## Risks
- The generic driver uses `vals.iter().zip(vals.iter())`, which pairs each element only with itself rather than generating a Cartesian product. That keeps execution cheap but materially narrows input coverage for binary intrinsics.
- The approach depends on `transmute` for both vector construction and comparison, so it is coupled to exact layout and lane ordering.
- Sample sets are intentionally finite and biased toward repeated-lane broadcasts; intrinsics whose behavior depends on lane-to-lane variation need separate bespoke tests.
- `NaN` handling is only safe here because results are converted to integer bit patterns before comparison; changing that strategy would make some floating-point cases unstable.

## Test/Build Signals
- Although this file contains no direct `#[test]` or `#[simd_test]` items, it is clearly test infrastructure: every public item is `pub(crate)` or macro-local and optimized for assertion generation.
- The value sets include boundary-oriented patterns and special floating-point values, signaling that test authors want bit-precise regressions rather than only nominal arithmetic coverage.
- The generated helper inventory covers scalar and wide (`q`) vector variants across signed, unsigned, and floating-point shapes, indicating broad intended reuse across the ARM intrinsic suite.
