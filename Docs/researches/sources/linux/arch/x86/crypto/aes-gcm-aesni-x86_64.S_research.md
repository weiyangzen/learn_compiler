# Research: sources/linux/arch/x86/crypto/aes-gcm-aesni-x86_64.S

## Purpose
This file implements x86_64 AES-GCM using AES-NI, PCLMULQDQ, and either SSE4.1-style or AVX-coded 128-bit vector operations. It covers GHASH precomputation, AAD processing, encryption/decryption updates, and final tag generation/verification.

## Important APIs/Data Structures
- Macro-generated exported functions:
  - `aes_gcm_precompute_aesni`, `aes_gcm_aad_update_aesni`, `aes_gcm_enc_update_aesni`, `aes_gcm_dec_update_aesni`, `aes_gcm_enc_final_aesni`, `aes_gcm_dec_final_aesni`
  - AVX-coded twins with `_aesni_avx` suffixes.
- Key-structure offsets: `OFFSETOF_AESKEYLEN`, `OFFSETOF_AESROUNDKEYS`, `OFFSETOF_H_POWERS`, `OFFSETOF_H_POWERS_XORED`, `OFFSETOF_H_TIMES_X64`.
- Core macros: `_ghash_mul`, `_ghash_mul_noreduce`, `_ghash_reduce`, `_ghash_update_begin_8x`, `_ghash_update_continue_8x`, `_aes_gcm_precompute`, `_aes_gcm_aad_update`, `_aes_gcm_update`, `_aes_gcm_final`.

## Control Flow
Precompute derives the GHASH subkey `H` by AES-encrypting a zero block, byte-reflects it into the internal representation, and stores powers `H^1..H^8` plus auxiliary forms. AAD update GHASHes full and final partial AAD blocks. Data update interleaves AES-CTR encryption/decryption with GHASH accumulation, using an 8-block steady-state loop for large inputs and unreduced GHASH accumulation for shorter tails. Finalization folds total AAD/data lengths into GHASH, encrypts the initial counter block to create the authentication mask, XORs that with the finalized GHASH accumulator, then either stores the tag or verifies it in constant time against the transmitted tag.

## Dependencies
- Requires a key structure layout from the surrounding AES-NI GCM glue code.
- Depends on AES-NI, PCLMULQDQ, and optionally AVX; dispatch must prevent execution on unsupported CPUs.
- Uses kernel linkage macros and fixed-offset memory operands rather than the generic crypto API directly.

## Integration Points
- Built into the 64-bit `aesni-intel` object set under `CONFIG_CRYPTO_AES_NI_INTEL`.
- Supplies the low-level AES-GCM fastpaths while higher-level C code manages key setup, dispatch, and crypto-API registration.

## Risks
- GHASH math is heavily optimized and nontrivial: Karatsuba multiplication, reflected-bit representation, and mixed AES/GHASH scheduling make maintenance error-prone.
- The code relies on exact struct offsets for precomputed key material; drift in the owning C structure would silently corrupt results.
- Tail handling and constant-time tag verification are security-sensitive.

## Test/Build Signals
- Build signal is successful assembly of both plain-AESNI and AVX-coded symbol sets.
- Runtime signal is correct GCM encrypt/decrypt/tag verification for full and partial blocks, plus interoperability with higher-level AES-NI glue and crypto self-tests elsewhere in the kernel.
