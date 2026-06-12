# Research: sources/linux/lib/crypto/x86/gf128hash.h

## Purpose
This header provides x86_64 architecture hooks for GHASH and POLYVAL finite-field multiplication and block hashing, using PCLMULQDQ and an AVX variant where available.

## Important APIs/Data Structures
`NUM_H_POWERS` is 8 and must match `polyval_key.h_powers`. Static keys `have_pclmul` and `have_pclmul_avx` gate accelerated paths. Declared assembly APIs are `polyval_mul_pclmul()`, `polyval_mul_pclmul_avx()`, `ghash_blocks_pclmul()`, and `polyval_blocks_pclmul_avx()`. Hook functions include `polyval_preparekey_arch()`, `ghash_mul_arch()`, `polyval_mul_arch()`, `ghash_blocks_arch()`, and `polyval_blocks_arch()`.

## Control Flow
POLYVAL key preparation stores the raw key as the highest power and computes lower powers by repeated multiplication, using AVX PCLMUL when available and generic multiplication otherwise. Single multiply hooks enter a kernel FPU section and call AVX or non-AVX PCLMUL, else generic. Block hooks process at most 4 KiB per FPU section, call the accelerated GHASH/POLYVAL block functions, and advance data pointers until all blocks are consumed.

## Dependencies
The header depends on `<asm/fpu/api.h>`, x86 CPUID feature checks, static keys, `irq_fpu_usable()`, generic GHASH/POLYVAL functions and structures, and assembly symbols from `ghash-pclmul.S` plus the AVX POLYVAL implementation elsewhere in the x86 crypto directory.

## Integration Points
It defines hook macros such as `polyval_preparekey_arch`, `ghash_blocks_arch`, and `gf128hash_mod_init_arch` for the generic `gf128hash` implementation. The optimized functions operate on generic `struct polyval_elem`, `struct ghash_key`, and `struct polyval_key` objects.

## Risks
PCLMUL paths require valid FPU context; misuse in interrupt context would be unsafe. GHASH and POLYVAL have different byte/bit ordering conventions, so dispatch must call the correct block kernel. Precomputed `h_powers` count is guarded by `static_assert`, but layout changes still require review.

## Test/Build Signals
Build success verifies hook and structure compatibility. Runtime signals come from GHASH/POLYVAL known-answer tests, AEAD mode tests such as GCM/GCM-SIV users, and cross-checks on CPUs with and without PCLMUL/AVX support.
