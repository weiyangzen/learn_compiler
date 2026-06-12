# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/sse41.rs

## Purpose
This file exposes the 64-bit element extract/insert intrinsics added with SSE4.1 for `x86_64`.

## Important APIs/Data Structures
The public APIs are `_mm_extract_epi64` and `_mm_insert_epi64`. They operate on `__m128i`, use `simd_extract` and `simd_insert` on `i64x2` views, and require the index argument to be compile-time constant via `#[rustc_args_required_const]`.

## Control Flow
Both functions mask `imm8 & 1` and use a two-arm `match` to select lane 0 or lane 1. `_mm_insert_epi64` converts the updated `i64x2` back into `__m128i` using `transmute`. Tests verify both the nominal index and an out-of-range index with the same low-bit value, confirming the lane-mask behavior.

## Dependencies
Implementation depends on shared SIMD helpers from `simd_llvm::*`, x86 vector types, and `mem::transmute`. Tests use `stdarch_test::{assert_instr, simd_test}`.

## Integration Points
This module is re-exported from `x86_64/mod.rs` and complements the shared x86 SSE4.1 API with 64-bit-lane operations that only make sense on the 64-bit target.

## Risks
The low-bit masking of `imm8` is intentional but easy to misunderstand if consumers expect stricter index validation. The `transmute` relies on vector layout compatibility. Because the index must be const, misuse tends to surface at compile time rather than runtime.

## Test/Build Signals
Both functions are target-feature gated and instruction-asserted, with a platform conditional on the extract instruction expectation. The tests explicitly cover lane selection and masking behavior for noncanonical immediate values.
