# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/sse4a.rs

## Purpose
This module exposes AMD SSE4a intrinsics for bitfield extraction/insertion in the low 64 bits of an `__m128i` and for non-temporal scalar stores of `f64` and `f32`. It is a narrow wrapper over LLVM x86 SSE4a intrinsics.

## Important APIs/Data Structures
- `_mm_extract_si64(x, y)` extracts a variable bit range from the low 64-bit lane of `x`, with control bits encoded in `y`.
- `_mm_insert_si64(x, y)` inserts a bit range from `y` into `x`, again using control bits packed into `y`.
- `_mm_stream_sd` and `_mm_stream_ss` perform non-temporal stores of the low lane of `__m128d` and `__m128`.
- Data moves through `__m128i`, `__m128d`, `__m128`, `i64x2`, and `i8x16`, with `transmute` used to cross the ABI boundary.
- There are commented-out FIXMEs for immediate-form extract/insert intrinsics that are blocked on issue `#248`.

## Control Flow
- Each public intrinsic is a thin shim: reinterpret the input vector lanes, call the LLVM intrinsic or store intrinsic, then transmute back if a vector result is produced.
- `_mm_extract_si64` routes to `llvm.x86.sse4a.extrq`; `_mm_insert_si64` routes to `llvm.x86.sse4a.insertq`.
- The stream-store functions directly forward the pointer and vector value to `movntsd`/`movntss`.
- No extra validation is performed on control encodings, alignment beyond what the ISA expects, or undefined control cases documented in the comments.

## Dependencies
- Imports `crate::core_arch::{simd::*, x86::*}` for vector lane types and x86 ABI types.
- Uses `crate::mem::transmute` to convert LLVM-lane representations to `__m128i`.
- Declares four LLVM-linked functions: `extrq`, `insertq`, `movnt.sd`, and `movnt.ss`.
- Tests rely on `stdarch_test::{assert_instr, simd_test}` plus x86 test helpers like `assert_eq_m128i`.

## Integration Points
- This file contributes to the `std::arch::x86`/`x86_64` SSE4a surface and is only meaningful on CPUs that advertise the `sse4a` feature.
- The store intrinsics integrate with aligned or ordinary Rust memory via raw pointers; the tests wrap arrays in aligned structs to make the memory layout explicit.
- The bitfield intrinsics integrate with sibling helpers such as `_mm_setr_epi64x` for constructing test vectors and extracting low-lane semantics.

## Risks
- The extract/insert semantics contain several explicitly undefined cases, especially when `length == 0 && index > 0` or when `index + length > 64`; the wrappers do not guard against them.
- The APIs are `unsafe` and assume valid pointers and CPU support.
- Non-temporal stores have memory-ordering and cache-behavior implications that the wrapper intentionally leaves to the caller.
- The immediate-form intrinsics are absent, so users only get the control-vector variants in this module.

## Test/Build Signals
- The test module covers both bitfield operations and both non-temporal stores with concrete bit patterns and memory mutation checks.
- `#[cfg_attr(test, assert_instr(...))]` checks that the wrappers lower to `extrq`, `insertq`, `movntsd`, and `movntss`.
- The tests use `#[simd_test(enable = "sse4a")]`, so they only run when the target feature is available.
- The presence of unresolved FIXMEs around the immediate variants signals incomplete feature parity rather than a broken implementation of the exported functions.
