# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/abm.rs

## Purpose
This module exposes the x86_64 ABM-related intrinsics implemented in stdarch: leading-zero count and population count for 64-bit integers. It is intentionally small because the underlying operations map cleanly to Rust scalar methods.

## Important APIs/Data Structures
- `_lzcnt_u64(x: u64) -> u64` counts leading zero bits and returns `64` for input `0`.
- `_popcnt64(x: i64) -> i32` counts set bits in a signed 64-bit input and returns the count as `i32`.
- There are no custom structs or vector types in this file; the entire API is scalar.

## Control Flow
- `_lzcnt_u64` delegates directly to `x.leading_zeros()` and widens the result to `u64`.
- `_popcnt64` delegates directly to `x.count_ones()` and narrows the result to `i32`.
- `#[target_feature(enable = "...")]` gates the wrappers so codegen can choose `lzcnt` and `popcnt`.

## Dependencies
- Under test, the file imports `stdarch_test::assert_instr` and `stdarch_test::simd_test`.
- Tests use `crate::core_arch::arch::x86_64::*` to resolve the intrinsic names through the public architecture module.
- There is no LLVM extern block because the implementation uses Rust scalar primitives instead.

## Integration Points
- This file contributes to the public `std::arch::x86_64` ABM API surface.
- The note in the module docs that POPCNT and LZCNT have their own CPUID bits is important for callers doing runtime feature detection.
- These wrappers are suitable building blocks for higher-level bitset, compression, or integer-algorithm code without involving SIMD vectors.

## Risks
- The API names are architecture-feature-specific, but the implementations are plain Rust scalar operations; the correctness of instruction selection depends on backend behavior plus the target-feature annotations.
- `_popcnt64` takes `i64`, which is semantically fine for bit counting but easy to misread as signed arithmetic rather than bit-pattern counting.
- Because the module is x86_64-only, equivalent x86 support must live elsewhere or remain unavailable.

## Test/Build Signals
- There are two focused `#[simd_test]` runtime tests, one for each intrinsic.
- `assert_instr(lzcnt)` and `assert_instr(popcnt)` validate that the wrappers lower to the intended instructions in test builds.
- The small scope and direct implementations make this module low complexity and comparatively low maintenance risk.
