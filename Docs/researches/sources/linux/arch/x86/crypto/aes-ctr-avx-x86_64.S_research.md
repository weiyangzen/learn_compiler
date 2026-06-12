# Research: sources/linux/arch/x86/crypto/aes-ctr-avx-x86_64.S

## Purpose
This file implements high-throughput x86_64 AES-CTR and AES-XCTR keystream generation/XOR routines for three feature sets: AES-NI+AVX, VAES+AVX2, and VAES+AVX512BW/VL+BMI2.

## Important APIs/Data Structures
- Macro-generated exported functions:
  - `aes_ctr64_crypt_aesni_avx`
  - `aes_xctr_crypt_aesni_avx`
  - `aes_ctr64_crypt_vaes_avx2`
  - `aes_xctr_crypt_vaes_avx2`
  - `aes_ctr64_crypt_vaes_avx512`
  - `aes_xctr_crypt_vaes_avx512`
- Core macros: `_aes_ctr_crypt`, `_prepare_2_ctr_vecs`, `_aesenc_loop`, `_aesenclast_and_xor`, `_xor_data`, `_load_partial_block`, `_store_partial_block`.
- Read-only constants: byte-swap mask, counter patterns, and vectorized increments.

## Control Flow
The main macro builds one, two, four, or eight vectorized counter blocks depending on the remaining input length and vector width, XORs them with the zero-th round key, performs all AES rounds, and XORs the resulting keystream with source data into the destination buffer. Large inputs use an 8-vector steady-state loop; tails drop to 4-, 2-, or sub-vector handling. Regular CTR byte-swaps the little-endian counter into the AES big-endian block format, while XCTR keeps the little-endian arithmetic model and XORs with a fixed IV. Partial trailing bytes are handled with scalar overlap loads/stores when AVX512 masking is unavailable.

## Dependencies
- Expects a prepared `struct crypto_aes_ctx` layout with round keys and key length at fixed offsets.
- Uses AES-NI/VAES and AVX-family instructions; runtime dispatch must happen in the higher-level AES-NI glue.
- Uses kernel linkage/type macros only; no direct crypto-API registration here.

## Integration Points
- Built into the `aesni-intel` composite object on 64-bit builds under `CONFIG_CRYPTO_AES_NI_INTEL`.
- Provides the mode-specific fastpaths for AES CTR/XCTR while key setup and algorithm registration live elsewhere.

## Risks
- Counter semantics are intentionally split between caller and callee; the caller must handle high-word carry and state updates correctly.
- Multiple vector-width variants share one macro body, so changes can unintentionally affect all dispatch targets.
- Partial-block logic is delicate and register-convention heavy.

## Test/Build Signals
- Build signal is successful assembly of all six symbols into the 64-bit AES-NI object set.
- Runtime signal is correct CTR/XCTR encryption across full-block and final partial-block inputs on the corresponding CPU feature sets.
