# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/bmi1.rs

## Purpose
This file implements the BMI1 scalar bit-manipulation intrinsics exposed by the Rust x86 stdarch layer. It covers bit extraction, logical-and-not, lowest-set-bit helpers, and trailing-zero count operations.

## Important APIs/Data Structures
- `_bextr_u32` and `_bextr2_u32` extract bit ranges from a `u32`.
- `_andn_u32`, `_blsi_u32`, `_blsmsk_u32`, `_blsr_u32` implement common BMI1 bit tricks.
- `_tzcnt_u32` and `_mm_tzcnt_32` expose trailing-zero count in unsigned and signed return forms.
- `x86_bmi_bextr_32` is the sole LLVM-linked helper; several other operations are expressed directly in Rust with wrapping arithmetic and bitwise operators.

## Control Flow
- `_bextr_u32` packs `start` and `len` into an 8-bit control layout and delegates to `_bextr2_u32`.
- `_bextr2_u32` calls the LLVM `bextr` intrinsic.
- `_andn_u32`, `_blsi_u32`, `_blsmsk_u32`, `_blsr_u32`, and the `tzcnt` wrappers are straight-line Rust expressions with no branches.

## Dependencies
- `stdarch_test::assert_instr` for codegen assertions.
- `stdarch_test::simd_test` for feature-gated runtime tests.
- LLVM symbol `llvm.x86.bmi.bextr.32` for extraction.

## Integration Points
- Re-exported from `x86/mod.rs` as part of the top-level x86 intrinsic surface.
- Relies on compiler lowering plus `#[target_feature(enable = "bmi1")]` to map simple Rust expressions like `x.trailing_zeros()` or `!a & b` onto BMI1 instructions.
- The API is stable since `simd_x86` 1.27.0, so behavior is intended to match long-standing Intel intrinsic conventions.

## Risks
- Correct instruction selection depends on backend codegen; several functions do not call explicit LLVM BMI intrinsics.
- `_bextr_u32` masks `start` and `len` to 8 bits, matching the hardware control format but silently truncating larger caller inputs.
- The tests explicitly note a missing edge-case check for `_blsr_u32(0)`.

## Test/Build Signals
- Each wrapper carries an `assert_instr` annotation for the expected BMI1 instruction.
- Runtime tests validate representative bit patterns for extraction, masking, resetting, and trailing-zero behavior.
- The file includes both behavioral checks and instruction-shape checks, which is useful because some implementations are pure Rust expressions.
