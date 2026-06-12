# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/neon/mod.rs

## Purpose
This module is the hand-written AArch64 NEON/ASIMD layer that complements the sibling `generated` module. It introduces AArch64-specific vector and aggregate types that do not exist in the shared ARM NEON surface, then exposes wrappers for selected LLVM NEON intrinsics, manual SIMD compositions, and table-lookup helpers that are specific to the 64-bit architecture.

## Important APIs/Data Structures
- `pub use self::generated::*` re-exports a large generated intrinsic surface; this file adds the non-generated pieces on top.
- `types!` defines AArch64-only scalar/vector wrappers such as `float64x1_t`, `float64x2_t`, `poly64x1_t`, `poly64_t`, `poly64x2_t`, and `poly128_t`.
- Aggregate tuple structs like `int8x16x2_t` through `int8x16x4_t`, plus unsigned and polynomial equivalents, model multi-register table inputs.
- `extern "C"` declarations bind Rust wrappers to `llvm.aarch64.neon.*` intrinsics for horizontal reductions, pairwise operations, table lookup, polynomial multiply, and float-to-int conversion.
- Representative public wrappers include:
  - arithmetic and reductions: `vabsd_s64`, `vpaddq_*`, `vaddv*`, `vaddvq*`, `vmaxv*`, `vminv*`, `vpminq*`, `vpmaxq*`
  - vector construction/load: `vcombine_*`, `vld1q_f32`, `vld1q_s32`, `vld1q_u32`
  - table operations: `vtbl*`, `vtbx*`, `vqtbl*`, `vqtbx*`
  - conversion: `vcvtq_s32_f32`, `vcvtq_u32_f32`

## Control Flow
- The file first declares types and LLVM entry points, then layers safe-ish `unsafe` wrappers that mostly forward directly into the intrinsic binding.
- Several unsigned/polynomial wrappers are implemented by `transmute`-ing into the signed intrinsic shape and back, reusing one backend implementation for multiple ABI-compatible vector types.
- `vcombine_*` wrappers build wide vectors with `simd_shuffle*` operations instead of calling a dedicated backend intrinsic.
- `vtbl*` and `vtbx*` families use staged composition:
  - narrow 8-byte table operations widen inputs with `vcombine_*`
  - 3-table variants pad with `zeroed()`
  - some `tbx` variants compute an index-range mask with `simd_lt` and merge fallback lanes with `simd_select`
- Load helpers manually dereference pointer offsets and pack the elements into SIMD vectors; they intentionally avoid stronger-than-necessary alignment assumptions.
- Tests are extensive and focus on wrapper semantics, type conversions, range masking for table lookup, and observable arithmetic behavior.

## Dependencies
- Imports `crate::core_arch::{arm::*, simd_llvm::*}` for shared ARM vector types and portable SIMD helper intrinsics.
- Uses `crate::mem::{transmute, zeroed}` heavily for ABI reinterpretation and zero padding.
- Test code depends on `crate::core_arch::aarch64::test_support::*`, `crate::core_arch::arm::test_support::*`, `stdarch_test::{assert_instr, simd_test}`, and a separate `table_lookup_tests` module included by path.
- Relies on the sibling `generated` module for the majority of the NEON API surface.

## Integration Points
- Re-exported through `core_arch::aarch64` and `core_arch::arm` module trees as part of the public intrinsics API.
- Shares vector types and helper test generators with other architecture modules, especially AArch64 test support and common ARM SIMD definitions.
- The `#[target_feature(enable = "neon")]` annotations make these APIs part of the feature-gated codegen surface used by stdarch consumers.
- Path-based inclusion of `../../arm/neon/table_lookup_tests.rs` shows deliberate reuse of ARM-side test coverage for AArch64 table semantics.

## Risks
- The file relies heavily on `transmute`; any mismatch between wrapper type layout and LLVM intrinsic ABI would silently produce wrong code.
- Multiple type comments are marked `FIXME`, especially around polynomial and `f64` wrappers, which signals unresolved confidence in type modeling.
- Endianness-sensitive table lookup helpers are only compiled for little-endian targets; behavior outside that configuration is intentionally absent.
- Manual load helpers dereference raw pointers directly and depend on caller validity.
- Some tests note incomplete understanding of backend behavior, especially `vmull_p64`, which weakens confidence for less common intrinsics.
- Because this file reuses signed intrinsics for unsigned wrappers, subtle backend differences would be hard to notice without architecture-specific tests.

## Test/Build Signals
- Nearly every wrapper has `#[cfg_attr(test, assert_instr(...))]`, so tests verify emitted instructions in addition to semantics.
- Functional tests use `#[simd_test(enable = "neon")]`, which confirms runtime gating on hardware support.
- The module is explicitly compiled with `#![allow(non_camel_case_types)]`, consistent with ARM intrinsic naming conventions.
- Inclusion of shared table lookup tests and local exhaustive spot tests suggests this file is a high-value compatibility layer rather than generated boilerplate.
