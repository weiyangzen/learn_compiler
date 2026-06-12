# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/bmi2.rs

## Purpose
This file exposes BMI2 intrinsics for `x86_64`, covering high/low multiply split, zero-high-bits masking, and bit deposit/extract operations.

## Important APIs/Data Structures
The public API is `_mulx_u64`, `_bzhi_u64`, `_pdep_u64`, and `_pext_u64`. LLVM-linked externs `x86_bmi2_bzhi_64`, `x86_bmi2_pdep_64`, and `x86_bmi2_pext_64` implement the hardware-backed forms. `_mulx_u64` uses a plain `u128` intermediate instead of an LLVM intrinsic, writing the high half through `&mut u64`.

## Control Flow
`_mulx_u64` multiplies two `u64` values as `u128`, stores the upper 64 bits through the out-parameter, and returns the lower 64 bits. The other public wrappers forward almost directly to linked LLVM intrinsics. Tests execute each intrinsic with hand-checked bit patterns and a large multiply case.

## Dependencies
This file depends on LLVM x86 BMI2 intrinsics for `bzhi`, `pdep`, and `pext`, and on standard integer widening for `_mulx_u64`. Test dependencies are `stdarch_test::assert_instr` and `stdarch_test::simd_test`.

## Integration Points
`x86_64/mod.rs` publicly re-exports the module. Consumers generally combine these intrinsics with runtime feature probes from `std_detect` or with compile-time target-feature selection elsewhere in the crate ecosystem.

## Risks
All functions require `bmi2` support at runtime. `_mulx_u64` is semantically straightforward, but correctness depends on matching the instruction contract for the returned low half and written high half. The file is also split by `cfg(not(target_arch = "x86"))` around some instruction assertions, so validation differs across targets.

## Test/Build Signals
Each export has `#[target_feature(enable = "bmi2")]` and a corresponding `assert_instr` check in tests. The test suite validates deposit/extract masks, high-bit zeroing, and the exact decomposition of a large multiplication into low and high parts.
