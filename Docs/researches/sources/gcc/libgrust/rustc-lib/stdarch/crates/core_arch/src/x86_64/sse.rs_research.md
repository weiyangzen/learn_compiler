# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/sse.rs

## Purpose
This file adds the `x86_64`-specific SSE conversions that operate on 64-bit integer results or inputs, complementing the shared x86 SSE layer.

## Important APIs/Data Structures
The public APIs are `_mm_cvtss_si64`, `_mm_cvttss_si64`, and `_mm_cvtsi64_ss`. They use `__m128` from `crate::core_arch::x86::*` and forward to LLVM-linked externs `cvtss2si64`, `cvttss2si64`, and `cvtsi642ss`.

## Control Flow
Each public function is a direct wrapper around the corresponding LLVM intrinsic. Test control flow iterates through tables of float/integer pairs, constructs vectors with `_mm_setr_ps`, invokes the wrapper, and compares either scalar results or full vectors against expected values.

## Dependencies
Implementation depends on shared x86 SIMD type definitions and LLVM intrinsics for SSE conversion operations. Tests use `stdarch_test::simd_test` and imported assertion helpers from the `x86_64` arch namespace.

## Integration Points
The module is re-exported from `x86_64/mod.rs` and is used alongside the shared x86 SSE API. It fills the 64-bit lane-conversion gap that exists only on the 64-bit target.

## Risks
These wrappers inherit SSE runtime requirements and floating-point corner cases such as NaN conversion, overflow saturation to `i64::MIN`, and rounding-mode dependence for `_mm_cvtss_si64`. The file relies on LLVM to preserve exact instruction semantics.

## Test/Build Signals
Each export carries a target-feature gate and instruction assertion. The tests cover rounded versus truncated conversions, NaN/overflow paths, very large magnitudes, and the vector-lane replacement behavior of `_mm_cvtsi64_ss`, which gives better-than-minimal semantic coverage.
