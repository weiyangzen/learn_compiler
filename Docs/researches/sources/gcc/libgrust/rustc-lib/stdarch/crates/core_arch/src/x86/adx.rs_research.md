# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/adx.rs

## Purpose
This file wraps x86 carry/borrow arithmetic helpers used for multi-precision integer code. It exposes add-with-carry and subtract-with-borrow operations over 32-bit operands.

## Important APIs/Data Structures
- Foreign bindings:
  - `llvm_addcarry_u32(a: u8, b: u32, c: u32) -> (u8, u32)`
  - `llvm_addcarryx_u32(a: u8, b: u32, c: u32, d: *mut u8) -> u8`
  - `llvm_subborrow_u32(a: u8, b: u32, c: u32) -> (u8, u32)`
- Public APIs:
  - `_addcarry_u32(c_in, a, b, out) -> u8`
  - `_addcarryx_u32(c_in, a, b, out) -> u8`
  - `_subborrow_u32(c_in, a, b, out) -> u8`
- The API pattern is “write result through `out`, return carry/borrow flag”.

## Control Flow
- `_addcarry_u32` and `_subborrow_u32` call LLVM intrinsics that return tuples, then store the result part into `*out` and return the carry/borrow byte.
- `_addcarryx_u32` passes the output pointer directly to the intrinsic, after casting it to `*mut u8` because that matches the foreign signature.
- Only `_addcarryx_u32` is `#[target_feature(enable = "adx")]`; the other two correspond to older carry/borrow instructions and are not ADX-gated in this file.

## Dependencies
- Uses LLVM x86 intrinsics through foreign bindings in an `extern "unadjusted"` block.
- Test-only dependencies are `stdarch_test::assert_instr` and `stdarch_test::simd_test`.

## Integration Points
- This module is part of the x86 intrinsic family and is useful to bigint or cryptographic code that needs carry chains.
- It complements `aes.rs` in the sense that both files are low-level x86 wrappers around specific instruction families, but `adx.rs` is scalar and pointer-based rather than vector-based.

## Risks
- All public functions are `unsafe` because they write through raw mutable references expressed at the ABI boundary.
- The pointer cast in `_addcarryx_u32` is subtle and depends on the intrinsic contract rather than ordinary Rust typing.
- Callers must respect CPU feature availability for `_addcarryx_u32`.

## Test/Build Signals
- The functions are marked with `assert_instr(adc)` or `assert_instr(sbb)` and are stable since `1.33.0`.
- The local `tests` module is solid for behavior: it checks overflow, non-overflow, carry-in propagation, and a helper function case under `#[simd_test(enable = "adx")]`.
