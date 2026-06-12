# Research: sources/linux/lib/crypto/x86/blake2s.h

## Purpose
This header selects x86 SIMD implementations of BLAKE2s compression when possible, falling back to the generic implementation otherwise. It also bounds SIMD work to reduce long preemption-disabled intervals.

## Important APIs/Data Structures
It declares `blake2s_compress_ssse3()` and `blake2s_compress_avx512()`. Static keys `blake2s_use_ssse3` and `blake2s_use_avx512` record runtime feature availability. The local `blake2s_compress()` hook shadows the generic compression hook for the including source.

## Control Flow
If SSSE3 is unavailable or `may_use_simd()` is false, `blake2s_compress()` calls `blake2s_compress_generic()`. Otherwise it processes at most one page worth of BLAKE2s blocks per FPU section, calls AVX512 when its static key is enabled, else SSSE3, and loops until all blocks are processed. `blake2s_mod_init_arch()` enables SSSE3 and AVX512 static keys after checking CPUID and xstate support.

## Dependencies
The header depends on x86 CPU feature APIs, `kernel_fpu_begin()`/`kernel_fpu_end()`, `may_use_simd()`, static keys, `SZ_4K`, and BLAKE2s constants and generic functions from the including file.

## Integration Points
The macro `blake2s_mod_init_arch` exposes the init hook to the generic BLAKE2s module. The local `blake2s_compress()` function is the integration point used by generic update/final code once this architecture header is included.

## Risks
SIMD use must remain forbidden in contexts where `may_use_simd()` is false. The page-sized batching is a scheduling tradeoff; increasing it could affect latency. AVX512 enablement requires xfeature checks, and enabling it on unsupported kernel xstate would be unsafe.

## Test/Build Signals
Build success confirms the generic include contract and assembly declarations match. Runtime BLAKE2s tests should pass on generic, SSSE3, and AVX512 paths; performance logs or benchmarks can confirm dispatch but correctness tests are the primary signal.
