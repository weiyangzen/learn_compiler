# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/bmi.rs

## Purpose
This file exposes `x86_64` BMI1 bit-manipulation intrinsics as Rust functions. It wraps a mix of LLVM intrinsics and Rust arithmetic identities so callers can use standardized BMI1 operations from `core_arch`.

## Important APIs/Data Structures
Key exports are `_bextr_u64`, `_bextr2_u64`, `_andn_u64`, `_blsi_u64`, `_blsmsk_u64`, `_blsr_u64`, `_tzcnt_u64`, and `_mm_tzcnt_64`. The only foreign item is `x86_bmi_bextr_64`, linked to `llvm.x86.bmi.bextr.64`. There are no custom structs; the surface is purely scalar `u64`/`i64`.

## Control Flow
`_bextr_u64` packs `start` and `len` into the control word and forwards to `_bextr2_u64`. `_bextr2_u64` delegates to the LLVM intrinsic. The other wrappers compute semantics directly with bitwise or standard-library operations such as `wrapping_neg`, `wrapping_sub`, and `trailing_zeros`. Test flow is direct input/output checking under `#[simd_test(enable = "bmi1")]`.

## Dependencies
The file depends on LLVM for `bextr`, on standard integer methods for the other implementations, and on `stdarch_test::{assert_instr, simd_test}` in tests. It also imports `crate::core_arch::{x86::*, x86_64::*}` in the test module for namespace parity.

## Integration Points
`x86_64/mod.rs` re-exports this module, so these functions become part of the public x86_64 intrinsic namespace. Runtime feature detection is not performed here; callers are expected to ensure the `bmi1` target feature is valid before execution.

## Risks
The wrappers are unsafe because `#[target_feature(enable = "bmi1")]` makes calling them on unsupported CPUs undefined. The file also contains architecture-specific `cfg(not(target_arch = "x86"))` exceptions for instruction-assert tests, so test expectations vary by target. A visible gap is the TODO noting that `_blsr_u64(0)` behavior is not tested.

## Test/Build Signals
Every export is annotated with `assert_instr` in test builds, which gives codegen-level validation. The test module checks representative semantic cases for extraction, masks, trailing-zero count, and bit reset behavior. Stability annotations show the API is part of the stabilized `simd_x86` surface.
