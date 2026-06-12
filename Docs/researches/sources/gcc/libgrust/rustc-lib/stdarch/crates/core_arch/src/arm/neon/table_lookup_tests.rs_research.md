# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/arm/neon/table_lookup_tests.rs

## Purpose
This file is a dedicated semantic test suite for NEON table lookup intrinsics. It verifies ARM `vtbl*`/`vtbx*` behavior and, when targeting AArch64, extends coverage to `vqtbl*`/`vqtbx*` families.

## Important APIs/Data Structures
- `test_vtbl!` generates one `#[simd_test(enable = "neon")]` function per table-lookup case.
- `test_vtbx!` does the same for the extended table-lookup family that falls back to an extension vector when indices are out of range.
- The tests exercise types imported from `super::*`, plus architecture-specific SIMD/vector types from `crate::core_arch::{arm,aarch64}::*` and `crate::core_arch::simd::*`.
- `std::mem::transmute` is used to turn literal arrays into vector/table structs and to reinterpret results back into comparable vector forms.

## Control Flow
- Each macro expansion follows the same pattern:
  - Build the source table from a literal array and transmute it into the intrinsic’s table operand type.
  - Optionally build an extension vector for `vtbx`/`vqtbx`.
  - For each control vector, call the target intrinsic, transmute the result to a comparable vector type, transmute the expected literal array, then `assert_eq!`.
- The file is organized as a large case matrix:
  - Always-enabled ARM/AArch64-shared cases for `vtbl{1-4}` and `vtbx{1-4}` over signed, unsigned, and polynomial 8-bit forms.
  - `#[cfg(target_arch = "aarch64")]` sections for widened AArch64-only `vqtbl*` and `vqtbx*` forms with 16-byte vectors and multi-register tables.

## Dependencies
- Direct dependency on the implementation module through `use super::*;`.
- Architecture-conditional imports from `crate::core_arch::arm::*` and `crate::core_arch::aarch64::*`.
- Vector comparison and construction support from `crate::core_arch::simd::*`.
- Test harness support from `stdarch_test::simd_test`.

## Integration Points
- This file is not a standalone module; it is included from `arm/neon/mod.rs` only for test builds and only on little-endian targets.
- The case matrix is tightly aligned with the tuple-table structs and table lookup wrappers defined in `arm/neon/mod.rs`.
- It serves as the main cross-architecture behavioral bridge between the ARM implementation and the AArch64-compatible semantics expected by the same API family.

## Risks
- The tests rely on `transmute` and exact layout compatibility between arrays, vector types, and tuple table types; any layout drift would invalidate the harness.
- Expected results are manually encoded. That gives precise regression coverage, but large literal matrices are also easy to get wrong or to incompletely update during API changes.
- Coverage is broad within the lookup family, but it is target-gated. Unsupported architectures or disabled NEON targets never exercise this file.

## Test/Build Signals
- The entire file is test code, and every generated function is marked `#[simd_test(enable = "neon")]`, indicating these cases are intended to run only where NEON support is active.
- Extensive `#[cfg(target_arch = "aarch64")]` usage shows that AArch64 coverage is additive rather than replacing the shared ARM cases.
- The presence of both in-range and out-of-range control indices is a strong signal that the contract being validated includes zero-fill and extension-vector fallback semantics, not just happy-path index selection.
