# Research: sources/linux/arch/arm64/crypto/sm4-ce-gcm-core.S

## Purpose
This assembly file implements the fused SM4-GCM backend for arm64 Crypto Extensions plus PMULL. It builds the GHASH multiplication table, updates GHASH state, and performs combined CTR-mode SM4 encryption/decryption with authentication.

## Important APIs/Data Structures
- Exported symbols are `sm4_ce_pmull_ghash_setup`, `pmull_ghash_update`, `sm4_ce_pmull_gcm_enc`, and `sm4_ce_pmull_gcm_dec`.
- `RH1` through `RH4` hold precomputed GHASH powers; `RHASH` holds the running authentication accumulator.
- Macro families `PMUL_128x128`, `REDUCTION`, `SM4_CRYPT_PMUL_128x128_BLK`, and `GTAG_HASH_LENGTHS` fuse SM4 round execution with GF(2^128) multiplication and final tag derivation.
- The code uses separate register layouts for encryption and decryption halves of the file to keep enough temporaries live.

## Control Flow
- `sm4_ce_pmull_ghash_setup` computes `H = E(K, 0^128)`, bit-reverses it for the PMULL representation, derives `H^2`, `H^3`, and `H^4`, and stores the table.
- `pmull_ghash_update` consumes blocks in four-block groups or one-block tails, bit-reverses inputs, multiplies by the precomputed powers, reduces, and stores the updated GHASH state.
- `sm4_ce_pmull_gcm_enc` loads the running GHASH state and counter, encrypts payload in four-block groups or tails, GHASHes ciphertext, and optionally folds in the final lengths block and `CTR0` tag masking.
- `sm4_ce_pmull_gcm_dec` performs the symmetric inverse: it GHASHes ciphertext while decrypting it, then optionally finalizes the authentication tag.
- Tail handling uses permutation tables so partial final blocks are zero-padded for GHASH while emitting only the requested bytes.

## Dependencies
- Includes `linux/linkage.h`, `linux/cfi_types.h`, `asm/assembler.h`, and `sm4-ce-asm.h`.
- Requires both SM4 and PMULL architectural support.

## Integration Points
- Called from `sm4-ce-gcm-glue.c`, which owns request walking, IV construction, authsize policy, and AAD hashing.
- Reuses the same SM4 round-key layout as the generic SM4 CE backend.
- The GHASH table format is private to this assembly/C pair and differs from the AES-GCM table layout.

## Risks
- This backend fuses confidentiality and integrity in one highly optimized path; changes are high-risk and require mode-level tests, not just block-level checks.
- The PMULL representation uses bit-reversed values and custom reduction constants, so mismatches with the glue-side setup will invalidate all tags.
- Partial-block paths are a common failure mode because the last ciphertext bytes must be both emitted correctly and padded correctly for GHASH.

## Test/Build Signals
- Registration is gated by both SM4 feature matching and an explicit `PMULL` runtime check in the glue layer.
- Correctness is indirectly tested through `gcm(sm4)` AEAD self-tests, especially non-block-aligned messages and tag verification failures.
- Link-time symbol matching between this file and `sm4-ce-gcm-glue.c` provides immediate ABI validation.
