# Research: sources/linux/arch/arm/crypto/ghash-ce-core.S

## Purpose
Implements the PMULL/crypto-extension assembly backend for GHASH and AES-GCM operations on 32-bit ARM.

## Important APIs/data structures
- Exported symbols: `pmull_ghash_update_p64`, `pmull_gcm_encrypt`, `pmull_gcm_decrypt`, `pmull_gcm_enc_final`, `pmull_gcm_dec_final`.
- Internal AES helpers `pmull_aes_encrypt`, `pmull_aes_encrypt_4x`, `pmull_aes_encrypt_final`.
- Polynomial reduction and aggregation macros such as `__pmull_reduce_p64` and `ghash_update`.

## Control flow
The backend uses PMULL polynomial multiplication on reversed 128-bit GHASH state and precomputed powers of the hash subkey. The `ghash_update` macro handles block aggregation, optional coupled AES encryption, and reduction back into GHASH state. Public GCM entry points process bulk blocks and then invoke specialized final routines that combine tail handling, length-block hashing, and tag production or verification.

## Dependencies
Requires `crypto-neon-fp-armv8` instructions on ARMv8-A in AArch32 and the calling ABI used by `ghash-ce-glue.c`. It relies on generic assembly linkage helpers only.

## Integration points
This is the compute engine for the AEAD glue in `ghash-ce-glue.c`, which prepares keys, manages scatterwalks, computes associated-data GHASH state, and registers the `gcm(aes)` / `rfc4106(gcm(aes))` algorithms.

## Risks
AES-GCM combines encryption and authentication, so counter, length-block, or GHASH reflection mistakes are catastrophic but may only appear on edge-case vectors. The aggregation-heavy assembly is optimized for throughput and is difficult to reason about without dedicated tests.

## Test/build signals
Build signal is successful assembly of the PMULL-enabled backend. Runtime validation depends on the glue module passing feature checks for both NEON and PMULL and on CryptoAPI self-tests for GCM variants.
