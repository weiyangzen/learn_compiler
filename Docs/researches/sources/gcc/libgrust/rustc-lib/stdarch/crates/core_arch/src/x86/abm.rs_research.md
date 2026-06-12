# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/abm.rs

## Purpose
This file implements a small x86 Advanced Bit Manipulation wrapper surface, specifically `lzcnt` and `popcnt` entry points.

## Important APIs/Data Structures
- `pub unsafe fn _lzcnt_u32(x: u32) -> u32`
- `pub unsafe fn _popcnt32(x: i32) -> i32`
- No custom data structures are introduced; the file operates on scalar integers only.

## Control Flow
- Both public functions are direct scalar wrappers with no branching.
- `_lzcnt_u32` delegates to Rust’s `leading_zeros()`.
- `_popcnt32` delegates to Rust’s `count_ones()` and casts the result back to `i32`.
- The important control point is compile-time CPU feature gating through `#[target_feature(enable = "lzcnt")]` and `#[target_feature(enable = "popcnt")]`.

## Dependencies
- Uses scalar integer methods from the standard core language rather than explicit LLVM foreign bindings.
- Test-only dependencies are `stdarch_test::assert_instr` and `stdarch_test::simd_test`.

## Integration Points
- This file contributes to the `core_arch::arch::x86` surface for ABM-related functionality.
- It is conceptually adjacent to other x86 feature modules like `adx.rs` and `aes.rs`, but is simpler because it uses native Rust bit operations instead of foreign intrinsics.

## Risks
- Runtime use on unsupported CPUs would be invalid if the caller does not respect the `target_feature` contract.
- Instruction selection depends on backend codegen recognizing the scalar operations under the enabled feature flags.

## Test/Build Signals
- Both functions carry `assert_instr` markers and are stable since `1.27.0`.
- The local `tests` module uses `#[simd_test(enable = "...")]` for both feature sets and checks simple representative values.
