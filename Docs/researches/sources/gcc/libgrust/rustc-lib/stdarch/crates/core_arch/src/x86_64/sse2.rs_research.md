# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86_64/sse2.rs

## Purpose
This file implements the `x86_64`-specific SSE2 wrappers for 64-bit scalar/vector conversion and non-temporal 64-bit store operations.

## Important APIs/Data Structures
The public APIs are `_mm_cvtsd_si64`, `_mm_cvtsd_si64x`, `_mm_cvttsd_si64`, `_mm_cvttsd_si64x`, `_mm_stream_si64`, `_mm_cvtsi64_si128`, `_mm_cvtsi64x_si128`, `_mm_cvtsi128_si64`, `_mm_cvtsi128_si64x`, `_mm_cvtsi64_sd`, and `_mm_cvtsi64x_sd`. The file uses `__m128d`, `__m128i`, `simd_extract`, `simd_insert`, `_mm_set_epi64x`, and `intrinsics::nontemporal_store`.

## Control Flow
Some wrappers are direct aliases to others, such as the `...si64x` variants. Conversion wrappers either call LLVM intrinsics or perform `simd_extract`/`simd_insert` on vector values. `_mm_stream_si64` forwards to `nontemporal_store`. Tests exercise scalar conversion behavior, alias consistency, vector pack/unpack logic, and successful non-temporal writes to heap memory.

## Dependencies
The file depends on shared x86 SIMD definitions, `simd_llvm::*`, crate intrinsics, and LLVM x86 SSE2 conversion intrinsics. Tests rely on `stdarch_test::simd_test` and boxed heap allocation from `std`.

## Integration Points
`x86_64/mod.rs` re-exports the module, and the functions interoperate with the broader x86 SSE2 namespace through shared vector constructors and assertion helpers. Alias functions preserve naming compatibility with Intel-style intrinsic spellings.

## Risks
The main correctness risks are feature gating, floating-point edge semantics, and ensuring alias pairs stay behaviorally identical. `_mm_stream_si64` also depends on correct pointer validity and memory ordering expectations from callers, even though the file itself does not add additional synchronization policy.

## Test/Build Signals
The file has broad local test coverage under `#[simd_test(enable = "sse2")]`, including NaN/infinity conversions, lane extraction/insertion, and a concrete non-temporal store. `assert_instr` annotations cover most wrappers, with conditional exclusions on Windows for `movq`-based expectations.
