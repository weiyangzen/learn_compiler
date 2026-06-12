# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/bmi2.rs

## Purpose
This file implements BMI2 scalar intrinsics for 32-bit operands: multiply-with-high-half extraction, zero-high-bits, parallel bit deposit, and parallel bit extract.

## Important APIs/Data Structures
- `_mulx_u32(a, b, hi)` returns the low 32 bits and writes the high 32 bits through a mutable reference.
- `_bzhi_u32(a, index)` zeroes bits at and above `index`.
- `_pdep_u32(a, mask)` and `_pext_u32(a, mask)` expose the BMI2 bit-scatter/bit-gather primitives.
- LLVM bindings: `x86_bmi2_bzhi_32`, `x86_bmi2_pdep_32`, `x86_bmi2_pext_32`.

## Control Flow
- `_mulx_u32` is implemented in plain Rust by widening to `u64`, multiplying, splitting high and low halves, and storing `hi`.
- The other three wrappers forward directly to LLVM BMI2 intrinsics.
- There is no control branching in public APIs beyond the mutable out-parameter write in `_mulx_u32`.

## Dependencies
- `stdarch_test::assert_instr` and `stdarch_test::simd_test`.
- LLVM BMI2 symbols for `bzhi`, `pdep`, and `pext`.

## Integration Points
- Re-exported by `x86/mod.rs`.
- `_mulx_u32` intentionally leans on backend instruction selection rather than an explicit LLVM `mulx` intrinsic. The file documents an LLVM bug and adjusts `assert_instr` expectations by target architecture.
- The API shape mirrors Intel's intrinsic conventions, including the `hi` out-parameter.

## Risks
- `_mulx_u32` depends on compiler codegen to become the intended non-flag-setting instruction; the comment notes an LLVM bug and test expectations already accept fallback `imul` or `mul`.
- All functions are target-feature gated and unsafe at call sites.
- `_mulx_u32` mutates caller-owned memory through `&mut u32`; misuse is limited, but callers still own aliasing correctness.

## Test/Build Signals
- `assert_instr` checks exist for all public wrappers, with target-dependent expectations for `_mulx_u32`.
- Runtime tests validate concrete `pdep`, `pext`, `bzhi`, and multiply-high/low behavior.
- The code documents backend instability explicitly, which is an important build signal for anyone changing codegen assumptions.
