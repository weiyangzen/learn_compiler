# Research: sources/linux/drivers/crypto/ti/dthev2-aes.c

## Purpose
Implements the TI DTHEv2 AES front-end for the Linux crypto API. The file exposes asynchronous `skcipher` algorithms for ECB/CBC/CTR/XTS and AEAD algorithms for GCM/CCM, translating crypto requests into register programming plus DMA transfers against the DTHEv2 AES engine.

## Important APIs/data structures
- `struct dthe_tfm_ctx`: per-transform key material, mode selection, authsize, and software fallback handles.
- `struct dthe_aes_req_ctx`: per-request encrypt/decrypt flag, padding buffer, and completion for DMA completion.
- `dthe_aes_run()` / `dthe_aead_run()`: crypto-engine workers that program registers, map scatterlists, submit DMA, and finalize requests.
- `cipher_algs[]` and `aead_algs[]`: algorithm registration tables consumed by `crypto_engine_register_*()`.
- Fallback helpers: `dthe_aes_do_fallback()` and `dthe_aead_do_fallback()`.

## Control flow
`*_setkey()` stores mode and key state, optionally synchronizing a fallback transform. Encrypt/decrypt entry points validate request shape, reject unsupported block semantics, and queue work to the shared crypto engine. Engine workers prepare padded scatterlists when hardware alignment rules require it, write keys/IV/control bits into the AES register block, submit RX/TX DMA descriptors, wait on a completion, optionally read back updated IVs or authentication tags, and finalize through `crypto_finalize_*_request()`. Registration happens in `dthe_register_aes_algs()`, which registers all skcipher and AEAD variants in one step.

## Dependencies
- Linux crypto engine and internal crypto APIs for `skcipher` / `aead`.
- DMAEngine and scatterlist helpers.
- TI common header types from `dthev2-common.h`.
- Hardware register access through MMIO.

## Integration points
- Called from `dthev2-common.c` via `dthe_register_aes_algs()` / `dthe_unregister_aes_algs()`.
- Uses the device-wide DMA channels and crypto engine allocated by the common driver.
- Exposes kernel-only algorithm names such as `ecb-aes-dthev2`, `gcm-aes-dthev2`, and `ccm-aes-dthev2`.

## Risks
- Hardware constraints force mixed behavior: ECB/CBC reject partial blocks, XTS falls back for ciphertext stealing, CTR pads manually, and CCM/GCM have multiple fallback-only cases.
- AEAD error handling is broad: any nonzero `ret` in `dthe_aead_run()` triggers software fallback, which can hide whether failure came from timeout, DMA setup, or authentication mismatch.
- The implementation depends on precise scatterlist slicing and DMA map/unmap symmetry; bugs here would corrupt payload or tag placement.
- The file documents a hardware workaround for AAD-only/tag-only sequencing, indicating known engine quirks.

## Test/build signals
- Built through the TI DTHEv2 driver and registered dynamically with `crypto_engine_register_skciphers()` / `crypto_engine_register_aeads()`.
- No direct selftests live in this file; practical validation signal is successful algorithm registration plus end-to-end crypto API use.
- Compile-time signal comes from use of kernel crypto, DMA, and MMIO interfaces defined in the TI driver stack.
