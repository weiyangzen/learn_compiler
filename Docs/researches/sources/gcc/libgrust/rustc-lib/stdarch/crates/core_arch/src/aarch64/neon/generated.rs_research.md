# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/neon/generated.rs

## Purpose
Contains generated AArch64 NEON intrinsic wrappers and corresponding tests for a subset of vector comparison, multiplication, and subtraction operations.

## Important APIs/data structures
- Generated public unsafe wrappers such as `vceq_u64`, `vceqq_u64`, `vcgt_s64`, `vcleq_f64`, `vcgeq_u64`, `vmulq_f64`, `vsubq_f64`
- Shared low-level vector operations like `simd_eq`, `simd_gt`, `simd_lt`, `simd_le`, `simd_ge`, `simd_mul`, `simd_sub`
- AArch64 vector types including `uint64x1_t`, `uint64x2_t`, `int64x1_t`, `float64x2_t`, `poly64x2_t`
- Test support: `assert_instr`, `simd_test`, and `transmute`

## Control flow
The file is generated and follows a strict pattern: each wrapper is annotated with `#[target_feature(enable = "neon")]`, a codegen assertion, and a one-line call into the appropriate generic SIMD primitive. The lower half is a test module with one `simd_test` function per wrapper family, constructing typed vector/scalar inputs, invoking the wrappers, and asserting exact result vectors. The generation notice at the top makes clear that edits should happen in the spec and generator, not here.

## Dependencies
- Depends on the surrounding AArch64 NEON module infrastructure and vector type definitions from `super::*`.
- Uses `stdarch_test` for instruction and runtime validation.
- Generated from `crates/stdarch-gen/neon.spec`.

## Integration points
- Re-exported by the parent `aarch64::neon` module and ultimately by `aarch64/mod.rs`.
- Demonstrates the standard generated-wrapper pattern used throughout `stdarch`.

## Risks
- Generated files are easy to accidentally patch in the wrong place; regeneration is the intended maintenance path.
- Backend or intrinsic-lowering changes can invalidate exact instruction assertions.
- The repeated transmute-based tests assume stable vector layouts.

## Test/build signals
- Strong codegen and runtime signal for the generated NEON wrapper pattern.
- Header comments and test structure also signal that this file is machine-generated infrastructure rather than hand-maintained logic.
