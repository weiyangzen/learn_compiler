# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/sse42.rs

## Purpose
This module exposes the SSE4.2 x86 intrinsic surface for string/text comparisons, CRC32 accumulation, and 64-bit packed integer comparison. It is a Rust stdarch wrapper layer that turns LLVM x86 intrinsics and SIMD operations into stable `core::arch` APIs guarded by `#[target_feature(enable = "sse4.2")]`.

## Important APIs/Data Structures
- `_SIDD_*` constants encode the `imm8` control bits for packed string instructions: operand width/signedness, compare mode, polarity, and whether the result is returned as an index or mask.
- `_mm_cmpistr*` and `_mm_cmpestr*` are the main string/text intrinsics. The implicit-length forms take two `__m128i` values and an `imm8`; the explicit-length forms also take `la` and `lb`.
- `_mm_crc32_u8`, `_mm_crc32_u16`, and `_mm_crc32_u32` wrap the SSE4.2 CRC32 instructions.
- `_mm_cmpgt_epi64` is implemented with `simd_gt` over `i64x2`, rather than through a dedicated LLVM x86 intrinsic.
- Core vector types are `__m128i`, `i8x16`, and related SIMD lane views produced by methods such as `as_i8x16()`.

## Control Flow
- Public wrappers first reinterpret the incoming `__m128i` values into the lane shape expected by LLVM intrinsics.
- The string-comparison entry points rely on `constify_imm8!` so the control byte becomes a compile-time constant before calling `pcmpistr*`/`pcmpestr*`.
- Mask-returning intrinsics transmute the SIMD result back to `__m128i`; flag/index-returning intrinsics forward scalar `i32` outputs directly.
- CRC wrappers are thin one-call shims around `llvm.x86.sse42.crc32.*`.
- `_mm_cmpgt_epi64` is pure Rust SIMD composition: compare lanes with `simd_gt`, then transmute the mask back to `__m128i`.

## Dependencies
- Imports `crate::core_arch::{simd::*, simd_llvm::*, x86::*}` for SIMD types, lane casts, helper macros, and x86 vector constructors.
- Uses `crate::mem::transmute` heavily to bridge between Rust SIMD lane types and ABI-facing vector types.
- Declares a large `extern "C"` block bound to LLVM symbols such as `llvm.x86.sse42.pcmpistrm128` and `llvm.x86.sse42.crc32.32.8`.
- Test instrumentation depends on `stdarch_test::{assert_instr, simd_test}`.

## Integration Points
- This file is part of the stdarch `x86` module tree and feeds the public `std::arch::x86`/`x86_64` intrinsic surface.
- Its tests consume helpers from the sibling x86 test support module, especially `assert_eq_m128i` and `_mm_setr_epi64x`.
- Callers are expected to combine `_SIDD_*` constants to build legal `imm8` values; misuse is possible because the API accepts raw `i32`.
- The examples and tests show intended integration with `_mm_loadu_si128`, feature detection macros, and string chunking code in higher-level consumers.

## Risks
- `imm8` is only partially type-safe: invalid or semantically inconsistent combinations are accepted and delegated to hardware behavior.
- The APIs are all `unsafe` and assume the caller has enabled SSE4.2 on the current CPU.
- The string intrinsics are subtle: implicit-length and explicit-length variants have different termination semantics, and mistakes around lengths or UTF-16 packing can silently produce wrong matches.
- Heavy reliance on `transmute` means the code depends on stable layout expectations for vector types and LLVM intrinsic signatures.
- The helper `str_to_m128i` in tests uses unchecked pointer copies; it is correct under its local assertion but highlights how easy it is to get memory assumptions wrong when building inputs.

## Test/Build Signals
- The file has an extensive `#[cfg(test)]` module covering every public compare variant, all three CRC wrappers, and `_mm_cmpgt_epi64`.
- Tests use representative byte strings, UTF-16-shaped inputs, and expected masks/indices rather than only smoke tests.
- `#[cfg_attr(test, assert_instr(...))]` is attached to the wrappers to validate code generation for the intended instruction names.
- The compile-time-constant requirement is explicit through `#[rustc_args_required_const]` on the `imm8`-driven APIs, which is an important build-time contract for downstream users.
