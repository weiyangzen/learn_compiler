# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/powerpc/vsx.rs

## Purpose
This file implements a focused subset of PowerPC VSX intrinsics. In the current surface it primarily introduces 128-bit two-lane 64-bit vector types and the `vec_xxpermdi` permute operation.

## Important APIs/Data Structures
- `types!` defines `vector_signed_long`, `vector_unsigned_long`, `vector_bool_long`, and `vector_double`.
- The internal `sealed::VectorPermDI` trait abstracts the permutation operation over those four vector wrappers.
- `unsafe fn xxpermdi(a: i64x2, b: i64x2, dm: u8) -> i64x2` is the core implementation, using `simd_shuffle2` with lane selections derived from the low two bits of `dm`.
- `pub unsafe fn vec_xxpermdi<T>(a: T, b: T, dm: u8) -> T` is the public generic wrapper and requires `T: sealed::VectorPermDI`.

## Control Flow
- Public calls enter `vec_xxpermdi`, which dispatches through the sealed trait.
- Each trait impl transmutes the public vector type to `i64x2`, calls `xxpermdi`, and transmutes the result back.
- `xxpermdi` uses a `match dm & 0b11` to choose one of four explicit shuffle patterns, reflecting the instruction’s immediate-controlled lane selection semantics.

## Dependencies
- Uses `crate::core_arch::simd::*` for `i64x2`.
- Uses `crate::core_arch::simd_llvm::*` for `simd_shuffle2`.
- Uses `crate::mem` for `transmute`.
- Test-only dependencies are `stdarch_test::assert_instr` and `stdarch_test::simd_test`.

## Integration Points
- Re-exported from `powerpc/mod.rs`, making it part of the public PowerPC architecture module.
- Shares the same `types!` and internal SIMD infrastructure used by the larger AltiVec and generic SIMD modules.
- Test imports switch between `arch::powerpc::*` and `arch::powerpc64::*`, indicating the API is meant to be common across both PowerPC widths.

## Risks
- Type safety is enforced by the sealed trait, but correctness still depends on `transmute` layout compatibility between the public VSX wrappers and `i64x2`.
- The instruction has endian-sensitive mnemonic expectations; the tests account for this, but maintenance changes must preserve semantic equivalence across endianness.
- `dm` is only partially validated by masking with `0b11`, so higher bits are ignored rather than rejected.

## Test/Build Signals
- `xxpermdi` has `assert_instr` expectations that vary by endianness.
- The local `tests` module uses `#[simd_test(enable = "vsx")]` for integer, mask, and floating-point vectors.
- The public API is explicitly gated with `#[target_feature(enable = "vsx")]`.
