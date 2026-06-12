# Research: sources/linux/lib/crypto/x86/chacha.h

## Purpose
This header implements x86_64 architecture dispatch for ChaCha and HChaCha, selecting SSSE3, AVX2, or AVX512VL assembly kernels when CPU features and SIMD context allow.

## Important APIs/Data Structures
It declares all SSSE3, AVX2, and AVX512VL assembly entry points. Static keys `chacha_use_simd`, `chacha_use_avx2`, and `chacha_use_avx512vl` record runtime feature availability. `chacha_advance()` computes how many 64-byte blocks a partial multi-block call consumes.

## Control Flow
`chacha_crypt_arch()` falls back to generic code if SIMD is unavailable or input is one block or less. Otherwise it processes at most `SZ_4K` per FPU section and calls `chacha_dosimd()`. `chacha_dosimd()` prefers AVX512VL, then AVX2, then SSSE3, choosing 8-, 4-, 2-, or 1-block kernels and advancing `state->x[12]` according to consumed blocks. `hchacha_block_arch()` uses SSSE3 when SIMD is enabled, else generic. `chacha_mod_init_arch()` enables static keys based on CPUID and xstate.

## Dependencies
The header depends on `<asm/simd.h>`, static keys, `kernel_fpu_begin()`/`kernel_fpu_end()`, `SZ_4K`, x86 feature bits, and generic ChaCha/HChaCha implementations from the including source.

## Integration Points
Defining `chacha_mod_init_arch` exposes the init hook to the generic ChaCha module. Local functions `chacha_crypt_arch()` and `hchacha_block_arch()` override or supplement generic code when this architecture header is included.

## Risks
The dispatcher owns counter advancement, so any mismatch between selected kernel width and `chacha_advance()` corrupts the stream. SIMD is chunked to page-sized work for latency; removing that would increase preemption-disabled time. Feature checks for AVX512VL also require AVX/AVX2 xstate because the kernels use the broader vector state.

## Test/Build Signals
Build success validates declarations and include contracts. Runtime tests should cover generic fallback, SSSE3, AVX2, AVX512VL, HChaCha, and lengths around one, two, four, eight blocks and 4 KiB chunk boundaries.
