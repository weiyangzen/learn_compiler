# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/ssse3.rs

## Purpose
This module implements the SSSE3 intrinsic surface for packed absolute value, byte shuffle, byte alignment, horizontal add/subtract, multiply-add, rounded high-multiply, and sign-application operations. Most functions are direct wrappers over LLVM SSSE3 intrinsics, with `_mm_alignr_epi8` implemented in Rust SIMD shuffle logic.

## Important APIs/Data Structures
- Arithmetic and sign APIs include `_mm_abs_epi8/16/32`, `_mm_hadd_epi16/32`, `_mm_hadds_epi16`, `_mm_hsub_epi16/32`, `_mm_hsubs_epi16`, `_mm_maddubs_epi16`, `_mm_mulhrs_epi16`, and `_mm_sign_epi8/16/32`.
- `_mm_shuffle_epi8` exposes byte-wise table lookup with zeroing on high-bit-set control bytes.
- `_mm_alignr_epi8` takes two `__m128i` values plus a constant byte offset and returns the low 16 bytes of the concatenated-and-shifted 32-byte stream.
- SIMD lane types used internally include `i8x16`, `u8x16`, `i16x8`, and `i32x4`, with `__m128i` as the public carrier type.

## Control Flow
- Most wrappers follow a uniform pattern: cast `__m128i` to the lane type expected by LLVM, call the intrinsic, then transmute the result back.
- `_mm_alignr_epi8` is the main custom implementation:
  - Converts the immediate offset to `u32`.
  - Returns an all-zero vector for shifts above 32 bytes.
  - For shifts between 17 and 32, rewrites the operation into a shift against a zero vector.
  - Uses a `match` over the constant shift and `simd_shuffle16` to generate the resulting byte permutation.
- This structure avoids depending on a dedicated LLVM palignr intrinsic while preserving constant-immediate lowering.

## Dependencies
- Imports `crate::core_arch::{simd::*, simd_llvm::*, x86::*}` and `crate::mem::transmute`.
- Declares LLVM SSSE3 bindings for `pabs*`, `pshufb`, `phadd*`, `phsub*`, `pmaddubsw`, `pmulhrsw`, and `psign*`.
- Uses `simd_shuffle16` and compile-time immediate handling from `simd_llvm`.
- Test support comes from `stdarch_test::{assert_instr, simd_test}` and x86 helper assertions.

## Integration Points
- This file populates the SSSE3 section of the public x86 intrinsic API.
- Sibling test utilities from `x86/test.rs` provide the equality helpers used throughout the module’s tests.
- Consumers typically combine these intrinsics with vector construction helpers such as `_mm_setr_epi8`, `_mm_setr_epi16`, and `_mm_setr_epi32`.
- The explicit `#[rustc_args_required_const(2)]` on `_mm_alignr_epi8` is an integration constraint for callers: the shift count must be compile-time constant.

## Risks
- `_mm_alignr_epi8` manually re-implements ISA semantics, so any shuffle-index mistake would be a semantic bug not caught by LLVM automatically.
- The public APIs are `unsafe` and rely on the caller to ensure SSSE3 support.
- Saturating operations and sign operations can be easy to misread at call sites because the vector types do not encode saturation or signedness in the function signatures.
- The code uses `transmute` pervasively, so it assumes the LLVM result vector layouts remain compatible with the Rust public ABI types.

## Test/Build Signals
- The test module is broad: every exported intrinsic family in the file has at least one dedicated test.
- `_mm_alignr_epi8` is tested across boundary cases `0`, `15`, `16`, `17`, and `33`, which is a strong signal for the custom control flow.
- `assert_instr` annotations verify expected instruction selection such as `pabsb`, `pshufb`, `palignr`, `phaddw`, and `psignb`.
- All runtime tests use `#[simd_test(enable = "ssse3")]`, so validation is feature-gated rather than unconditional.
