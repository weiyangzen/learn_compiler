# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/adx.rs

## Purpose
This module exposes carry-propagating and borrow-propagating 64-bit arithmetic helpers for x86_64. It wraps LLVM intrinsics for add-with-carry, ADX-style add-with-carryx, and subtract-with-borrow so multi-precision arithmetic code can access hardware carry chains through stable stdarch APIs.

## Important APIs/Data Structures
- `_addcarry_u64(c_in, a, b, out) -> u8` adds two `u64` values plus carry-in and returns carry-out while writing the sum through `out`.
- `_addcarryx_u64(c_in, a, b, out) -> u8` is the ADX-gated variant using `llvm.x86.addcarryx.u64`.
- `_subborrow_u64(c_in, a, b, out) -> u8` subtracts with borrow and returns the resulting borrow bit.
- The APIs use scalar integers plus an out-parameter reference rather than custom structs.
- The LLVM signatures differ slightly: `llvm_addcarry_u64` and `llvm_subborrow_u64` return tuples, while `llvm_addcarryx_u64` writes through a raw pointer and returns only the carry flag.

## Control Flow
- `_addcarry_u64` calls `llvm_addcarry_u64`, destructures the `(carry, sum)` tuple, stores the sum, and returns the carry byte.
- `_addcarryx_u64` forwards arguments to `llvm_addcarryx_u64`, casting `&mut u64` to `*mut u8` for the backend ABI expected by the intrinsic.
- `_subborrow_u64` mirrors `_addcarry_u64`: call intrinsic, write the resulting difference, return the borrow flag.
- Only `_addcarryx_u64` is explicitly gated by `#[target_feature(enable = "adx")]`; the plain addcarry/subborrow wrappers are available without that feature gate.

## Dependencies
- The file declares an `extern "unadjusted"` block for `llvm.x86.addcarry.64`, `llvm.x86.addcarryx.u64`, and `llvm.x86.subborrow.64`.
- Test support comes from `stdarch_test::{assert_instr, simd_test}`.
- Tests import the public `crate::core_arch::x86_64::*` API surface rather than internal helpers.

## Integration Points
- This module supports big-integer and cryptographic code that needs explicit carry propagation between limbs.
- The out-parameter API mirrors Intel-style intrinsic signatures and integrates naturally with loops that chain carries across limb arrays.
- Because only `_addcarryx_u64` requires ADX, callers can share some logic across older and newer x86_64 CPUs by selecting which wrapper to invoke.

## Risks
- The `extern "unadjusted"` ABI and raw pointer cast in `_addcarryx_u64` are backend-sensitive implementation details.
- The different feature-gating story between `_addcarry_u64` and `_addcarryx_u64` can be surprising to callers expecting the whole module to require ADX.
- The test named `test_addcarryx_u64` currently calls `_addcarry_u64` in all assertions instead of `_addcarryx_u64`, so it does not actually validate the ADX-specific wrapper at runtime.
- `assert_instr(adc)` on `_addcarryx_u64` suggests the generated instruction may not obviously communicate the intended distinction to readers without checking backend behavior.

## Test/Build Signals
- `_addcarry_u64` and `_subborrow_u64` have plain `#[test]` coverage with several carry/borrow edge cases.
- `_addcarryx_u64` has a feature-gated `#[simd_test(enable = "adx")]`, but the body appears to exercise the wrong function, reducing confidence in runtime coverage for the ADX path.
- `assert_instr` annotations are present for `adc` and `sbb`, so codegen is still checked even where runtime validation is imperfect.
