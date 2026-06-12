# Research: sources/linux/arch/arm64/crypto/aes-ce-ccm-glue.c

## Purpose
This file is the C glue layer for the arm64 AES-CCM implementation using ARMv8 Crypto Extensions. It adapts Linux AEAD requests to the assembly core and handles CCM-specific IV, AAD, and tag logic.

## Important APIs/data structures
The key functions are `ccm_setkey`, `ccm_setauthsize`, `ccm_init_mac`, `ce_aes_ccm_auth_data`, `ccm_calculate_auth_mac`, `ccm_encrypt`, and `ccm_decrypt`. It uses `struct crypto_aes_ctx` for expanded keys, `struct aead_request` and `struct skcipher_walk` for request traversal, and exports a single `struct aead_alg ccm_aes_alg` registered as `"ccm(aes)"`.

## Control flow
Setkey expands the AES key with `ce_aes_expandkey`. On encrypt or decrypt, the code validates and initializes the CCM IV, preserves the original IV for final tag encryption, walks scatterlists with `skcipher_walk_aead_*`, computes the AAD CBC-MAC via `ce_aes_mac_update`, invokes the assembly routine for payload blocks under `scoped_ksimd()`, and either appends the computed tag or compares the incoming tag with `crypto_memneq`.

## Dependencies
It depends on the generic AES key schedule, the assembly entry points in `aes-ce-ccm-core.S`, Linux crypto AEAD internals, scatterwalk helpers, and kernel SIMD management through `<asm/simd.h>`.

## Integration points
The file integrates with the arm64 crypto Makefile as part of `aes-ce-ccm.o`, with the crypto API algorithm registry, and with callers requesting `ccm(aes)` when the CPU advertises the `AES` feature.

## Risks
CCM has several correctness-sensitive boundaries: IV `L` validation, authsize constraints, AAD length tagging, and split handling of final partial blocks. Tag verification timing is hardened with `crypto_memneq`, but any mismatch between AAD MAC handling and the assembly payload path would break authentication.

## Test/build signals
The key signals are successful registration only on AES-capable CPUs, passing crypto API AES-CCM tests, and correct behavior for odd auth sizes, long associated data, and payloads not aligned to 16-byte blocks.
