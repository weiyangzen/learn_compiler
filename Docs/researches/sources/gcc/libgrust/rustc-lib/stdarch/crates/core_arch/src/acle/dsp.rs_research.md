# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/dsp.rs

## Purpose
This module implements a subset of ACLE DSP and saturating arithmetic intrinsics for AArch32 targets, focusing on halfword multiplies, saturating add/subtract, and multiply-accumulate operations that operate on packed 16-bit data.

## Important APIs/Data Structures
- `types!` defines packed 32-bit vector wrappers:
  - `int16x2_t`
  - `uint16x2_t`
- LLVM bindings cover `smul*`, `qadd`, `qsub`, and `smla*` instruction families.
- Public APIs include:
  - multiply forms: `__smulbb`, `__smulbt`, `__smultb`, `__smultt`, `__smulwb`, `__smulwt`
  - saturating arithmetic: `__qadd`, `__qsub`, `__qdbl`
  - multiply-accumulate forms: `__smlabb`, `__smlabt`, `__smlatb`, `__smlatt`, `__smlawb`, `__smlawt`

## Control Flow
- Most wrappers are one-line `transmute` adapters from packed vector wrappers into `i32` operands accepted by the LLVM intrinsic, then return the backend result directly.
- `__qdbl` is the only derived operation in this file; it doubles by reusing `arm_qadd(a, a)` instead of a separate intrinsic.
- Tests construct packed vectors with generic SIMD helper types, transmute them into the ACLE wrapper types, and compare scalar results against handwritten arithmetic.

## Dependencies
- Depends on `crate::mem::transmute`.
- Uses `stdarch_test::assert_instr` under tests and generic SIMD helper types from `crate::core_arch::simd`.
- The vector wrappers are specific to this ACLE layer but align with the broader ARM SIMD type system.

## Integration Points
- Conditionally re-exported by `acle/mod.rs` for supported AArch32 targets.
- `simd32.rs` imports `int16x2_t` from this file, making `dsp.rs` a foundational type provider for the wider packed-integer intrinsic surface.

## Risks
- `transmute`-based argument packing assumes the wrapper layout matches the backend `i32` view exactly.
- The public docs mention Q-flag and overflow side effects, but the wrappers do not surface status-register observation directly; callers must use separate register mechanisms if they care.
- This file is only a partial ACLE DSP implementation, so unsupported operations may cause uneven feature expectations across targets.

## Test/Build Signals
- Each wrapper has an `assert_instr` check tying it to a specific ARM mnemonic.
- Local tests cover representative semantics for every implemented family, which is a stronger signal than the placeholder-only ACLE modules nearby.
