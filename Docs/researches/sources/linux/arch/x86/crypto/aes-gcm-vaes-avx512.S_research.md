# Research: sources/linux/arch/x86/crypto/aes-gcm-vaes-avx512.S

## Purpose
This file is the highest-throughput AES-GCM implementation in this subset for x86_64 systems with VAES, VPCLMULQDQ, AVX512BW, AVX512VL, and BMI2. It uses 512-bit vectors and 32 SIMD registers to process 16 AES blocks per 4-vector GHASH batch, cache many round keys, and handle partial tails with AVX512 masking rather than the more complex overlap-and-shuffle logic used in the AVX2 variant.

## Important APIs/Data Structures
- Exported entry points:
  - `aes_gcm_precompute_vaes_avx512`
  - `aes_gcm_aad_update_vaes_avx512`
  - `aes_gcm_enc_update_vaes_avx512`
  - `aes_gcm_dec_update_vaes_avx512`
  - `aes_gcm_enc_final_vaes_avx512`
  - `aes_gcm_dec_final_vaes_avx512`
- Hard-coded `struct aes_gcm_key_vaes_avx512` layout:
  - AES key length at 0
  - AES round keys at 16
  - `h_powers` at 320
  - three zeroized padding blocks immediately after the powers array
- Key constants:
  - `.Lbswap_mask`
  - `.Lgfpoly` and `.Lgfpoly_and_internal_carrybit`
  - `.Lctr_pattern` and `.Linc_4blocks`
- Core macros:
  - GHASH primitives: `_ghash_mul_step`, `_ghash_mul`, `_ghash_mul_noreduce`, `_ghash_reduce`, `_ghash_square`
  - reduction helper `_horizontal_xor`
  - batched GHASH engine `_ghash_step_4x`, `_ghash_4x`
  - CTR/AES helpers `_vaesenc_4x`, `_ctr_begin_4x`, `_aesenclast_and_xor_4x`
  - generator macros `_aes_gcm_update` and `_aes_gcm_final`

## Control Flow
`aes_gcm_precompute_vaes_avx512` derives `H` by AES-encrypting the zero block, byte-reflects it, applies the required `x^-1` normalization for this GHASH representation, then computes and stores `H^16..H^1` in descending order. It also zeroes the three padding blocks used to simplify masked partial-vector loads later.

`aes_gcm_aad_update_vaes_avx512` has three main modes. For `1..16` bytes it uses AVX512 masking to zero-pad the last block and multiply by `H^1`. For large inputs it hashes 256 bytes per iteration by loading four 64-byte vectors, byte-reflecting them, and performing vectorized schoolbook carryless multiplication plus vectorized reduction. For the remaining `0..63` bytes it uses a mask and a dynamically selected `H^N..H^1` suffix so partial tails still map onto the correct power sequence.

`aes_gcm_enc_update_vaes_avx512` and `aes_gcm_dec_update_vaes_avx512` share one macro body. Large inputs are processed in 256-byte iterations. The code preloads the GHASH powers, caches the last several AES round keys in zmm registers, and interleaves GHASH and AES so port usage overlaps. Encryption pipelines one iteration ahead, hashing the ciphertext it just produced while encrypting the next counter batch; decryption can hash source ciphertext immediately. Residual data below 256 bytes falls to a 64-byte loop with masked loads/stores and a single unreduced-then-reduced GHASH accumulation across the remainder.

Finalization mirrors the AVX2 design: XOR the lengths block into the GHASH accumulator, multiply by `H^1`, encrypt counter block 1, then combine with the GHASH result to produce or validate the tag. Decrypt finalization uses AVX512 masking to truncate the computed comparison value to `taglen` bytes before `vptest`.

## Dependencies
- Depends on `linux/linkage.h`.
- Requires CPU support for VAES, VPCLMULQDQ, AVX512BW, AVX512VL, BMI2, and AVX512 xstate support; dispatch is done in C.
- Assumes the C-side key struct and offset assertions in `aesni-intel_glue.c`.
- Depends on caller-managed GCM state:
  - current counter passed as little-endian words
  - accumulator buffer passed in and out
  - only final update may be non-block-aligned

## Integration Points
- `aesni-intel_glue.c` chooses this file for `FLAG_VAES_AVX512`.
- `gcm_setkey()` populates the base AES key and invokes `aes_gcm_precompute_vaes_avx512`.
- `gcm_process_assoc()` and `gcm_crypt()` are the main C-side consumers of the AAD/update/final entry points.
- Registration logic lowers AVX512 algorithm priorities on CPUs marked `X86_FEATURE_PREFER_YMM`, so this implementation is integrated into runtime policy rather than being unconditional.

## Risks
- The implementation is deeply tied to AVX512 masking semantics; incorrect fallback or misunderstanding of zero-masking would affect short tails first.
- Struct layout drift is a high risk because the assembly assumes both the power-array offset and the presence of trailing padding blocks.
- The 256-byte pipeline intentionally overlaps GHASH and AES; maintenance changes that alter register allocation or instruction order can damage throughput or correctness.
- The tail loop depends on `bzhi` and the assumption that `DATALEN <= 255` in the masked path; changing the loop structure without preserving that invariant could invalidate masks.
- Priority demotion on `PREFER_YMM` means correctness bugs may appear only on selected AVX512 machines where this implementation actually wins dispatch.

## Test/Build Signals
- Build-time signals:
  - C `static_assert()` checks for offsets of `len`, `rndkeys`, `h_powers`, and `padding`
  - successful assembly with AVX512 mnemonics and mask operands
- Runtime signals:
  - algorithm registration only when CPU features and xfeatures are present
  - priority may drop to 1 on `PREFER_YMM` CPUs, which changes which implementation gets exercised
- Useful regression surfaces:
  - partial AAD and payload tails below 64 bytes
  - decryption tag checks for short tags
  - cross-checks between AVX2 and AVX512 implementations on the same plaintext/AAD inputs
