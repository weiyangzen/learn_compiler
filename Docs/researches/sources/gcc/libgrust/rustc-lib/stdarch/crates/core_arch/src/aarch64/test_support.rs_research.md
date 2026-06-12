# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/test_support.rs

## Purpose
This module is a test-only utility layer for AArch64 intrinsics. It generates repeated-value vectors, canonical value sets, and generic comparison harnesses so architecture tests can verify many wrapper functions without duplicating boilerplate.

## Important APIs/Data Structures
- Value-set macros:
  - `V_u64!()` returns representative `u64` bit patterns
  - `V_f64!()` returns representative `f64` values including infinities and `NaN`
- Conversion macros:
  - `to64!` and `to128!` transmute vector wrappers into comparable integer bit patterns
- Generic harness:
  - `test<T, U, V, W, X>(...)` drives pairwise verification
- Generator macros:
  - `gen_fill_fn!` creates helpers such as `fill_u64`, `fillq_f64`, `fill_p64`
  - `gen_test_fn!` creates higher-level harnesses such as `test_ari_f64`, `test_cmp_f64`, `testq_cmp_p64`

## Control Flow
- `test` iterates over `vals.iter().zip(vals.iter())`, effectively testing each sample value against itself rather than a Cartesian product.
- For each pair it:
  - constructs intrinsic input vectors via `fill1`
  - invokes the intrinsic under test via `test_fun`
  - computes an expected scalar result via `verify_fun`
  - re-packs the expected value with `fill2`
  - casts both actual and expected into a comparison-friendly representation
  - asserts equality with a detailed failure message
- Macro-generated helpers specialize this generic flow to `f64`, `u64`, and polynomial 64-bit vector cases.

## Dependencies
- Imports AArch64 NEON types, shared ARM items, and generic SIMD types from `crate::core_arch`.
- Uses `std::mem::transmute` to reinterpret vectors as scalar bit containers.
- Depends on `Vec` and debug/equality traits from the standard library because it is only compiled for tests.

## Integration Points
- Consumed by `aarch64/neon/mod.rs` tests to validate comparison and arithmetic wrappers involving 64-bit integer, floating-point, and polynomial vectors.
- Encodes the expected ABI/layout contract for AArch64 vector wrapper types by comparing through raw bit patterns.

## Risks
- Because `zip(vals.iter(), vals.iter())` only compares matching elements, coverage is narrower than full pairwise testing; cross-value interaction bugs can escape.
- `NaN` handling is compared via bit-pattern casting, which is intentional but means the harness checks exact representation, not IEEE semantic equality.
- Extensive `transmute` use makes the harness sensitive to vector layout assumptions.

## Test/Build Signals
- The entire module is clearly test infrastructure rather than production code.
- The generated helpers are used by many AArch64 NEON tests, which is a strong signal that these vector layout assumptions are considered stable and important.
