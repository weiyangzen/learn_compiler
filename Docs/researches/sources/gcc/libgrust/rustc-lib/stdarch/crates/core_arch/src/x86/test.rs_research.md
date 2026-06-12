# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/test.rs

## Purpose
This file is test infrastructure for x86 stdarch modules. It centralizes equality checks, lane extraction helpers, and small polyfills so individual intrinsic test modules can assert vector behavior without duplicating unsafe union logic.

## Important APIs/Data Structures
- Equality helpers:
  - `assert_eq_m128i`, `assert_eq_m128d`, `assert_eq_m128`
  - `assert_eq_m256i`, `assert_eq_m256d`, `assert_eq_m256`
  - `assert_eq_m512i`, `assert_eq_m512d`, `assert_eq_m512`
- Lane readers:
  - `get_m128d`, `get_m128`, `get_m256d`, `get_m256`
- Convenience constructor:
  - `_mm_setr_epi64x` reverses arguments to match the lane order expected in many tests.
- Architecture polyfills:
  - On `x86`, local implementations of `_mm_insert_epi64` and `_mm256_insert_epi64` emulate the 64-bit insert intrinsics through unions.
  - On `x86_64`, the same names are re-exported from `crate::core_arch::x86_64`.
- Most helpers use small unions to reinterpret SIMD registers as fixed arrays.

## Control Flow
- Integer-vector equality helpers compare raw array views directly.
- Floating-point equality helpers use ISA comparison intrinsics (`_mm_cmpeq_pd`, `_mm_cmpeq_ps`, `_mm256_cmp_*`, `_mm512_cmp_*`) plus movemask/mask checks instead of raw bit comparison.
- Getter helpers reinterpret the register as an array and index into it.
- The x86 polyfill insert helpers copy the vector into a union-backed array, mutate the requested lane, and return the reconstructed vector.

## Dependencies
- Imports `crate::core_arch::x86::*` for all SIMD types and comparison intrinsics.
- The `x86_64` polyfill branch re-exports from `crate::core_arch::x86_64`.
- The file uses only standard `assert_eq!`/`panic!`; it has no dedicated test module because it is itself support code.

## Integration Points
- This module is consumed pervasively by sibling test modules such as `sse4a.rs`, `sse42.rs`, `ssse3.rs`, `avx.rs`, and `avx2.rs`.
- Its `_mm_setr_epi64x` helper smooths over lane-order differences when tests are ported from vector-constructor styles that do not match Intel intrinsic naming.
- The x86-only polyfills let shared tests refer to `_mm_insert_epi64` and `_mm256_insert_epi64` even on 32-bit builds where the real intrinsics are unavailable.

## Risks
- The union-based reinterpretation assumes stable layouts for SIMD types and can become brittle if ABI assumptions change.
- Floating-point equality uses ordered equality comparisons, so NaN-containing vectors would intentionally fail equality checks even if bitwise payloads matched.
- Getter helpers do unchecked indexing from the caller’s perspective; misuse would panic or read the wrong conceptual lane.
- This file is support code, so defects here would cause misleading failures across many unrelated intrinsic tests.

## Test/Build Signals
- There are no direct unit tests in this file; validation is indirect through the large number of x86 and x86_64 intrinsic tests that depend on it.
- Target-feature annotations on helper functions (`sse`, `sse2`, `avx`, `avx2`) ensure the test harness only uses instructions valid for the vector width involved.
- The architecture-specific polyfill split is a build signal that test portability across `x86` and `x86_64` is an explicit design goal.
