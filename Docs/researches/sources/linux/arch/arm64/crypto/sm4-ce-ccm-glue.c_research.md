# Research: sources/linux/arch/arm64/crypto/sm4-ce-ccm-glue.c

## Purpose
This file exposes the SM4-CCM Crypto Extension backend as a Linux AEAD algorithm. It formats CCM control blocks, computes associated-data CBC-MAC input, drives the assembly encryption/decryption kernels across scatterwalks, and appends or checks authentication tags.

## Important APIs/Data Structures
- The AEAD context is a plain `struct sm4_ctx`, reused for both encryption and tag generation.
- Key routines are `ccm_setkey`, `ccm_setauthsize`, `ccm_format_input`, `ccm_calculate_auth_mac`, `ccm_crypt`, `ccm_encrypt`, and `ccm_decrypt`.
- The assembly helpers are `sm4_ce_cbcmac_update`, `sm4_ce_ccm_enc`, `sm4_ce_ccm_dec`, and `sm4_ce_ccm_final`.
- `ccm_format_input` builds the initial B0 block directly in the MAC buffer.

## Control Flow
- `ccm_setkey` expands the SM4 key using the shared Crypto Extension key expander.
- `ccm_setauthsize` accepts even tag sizes of at least four bytes.
- `ccm_format_input` validates the CCM `L` parameter encoded in `req->iv[0]`, zeroes the length field in the IV, sets CCM flags, and writes the message length into the B0 block.
- `ccm_calculate_auth_mac` encrypts the B0 state, folds in encoded associated-data length, then walks the AAD scatterlist, invoking `sm4_ce_cbcmac_update` on full blocks and buffering leftovers in the MAC block.
- `ccm_crypt` preserves `CTR0`, increments the working counter, optionally MACs AAD, processes payload blocks through the chosen assembly encrypt/decrypt kernel, and finalizes the tag with `sm4_ce_ccm_final`.
- Encrypt appends the tag to `req->dst`; decrypt recomputes the tag and returns `-EBADMSG` on mismatch.

## Dependencies
- Uses `asm/simd.h`, scatterwalk helpers, internal AEAD/skcipher walk support, and SM4 constants from `crypto/sm4.h`.
- Consumes exported helpers from `sm4-ce-core.S` and `sm4-ce-ccm-core.S`.

## Integration Points
- Registers `ccm(sm4)` as an AEAD implementation with priority 400.
- Integrates with generic kernel AEAD request flow and uses the standard Linux CCM IV layout conventions.
- Shares round-key generation with the broader SM4 CE implementation family.

## Risks
- `ccm_format_input` mutates `req->iv` in-place by zeroing the length field region; callers rely on the crypto API convention that the IV buffer is writable.
- AAD handling uses a mix of block and partial updates; regressions are most likely when `assoclen` is just below or above a block boundary.
- Authsize acceptance is less restrictive than some CCM variants, so compatibility depends on higher-level users requesting supported sizes.

## Test/Build Signals
- `module_cpu_feature_match(SM4, sm4_ce_ccm_init)` ensures the algorithm only registers on CPUs with SM4 support.
- The algorithm table and explicit `maxauthsize` settings provide clear crypto API build-time wiring.
- End-to-end validation comes from kernel CCM AEAD tests, especially AAD-heavy and short-message cases.
