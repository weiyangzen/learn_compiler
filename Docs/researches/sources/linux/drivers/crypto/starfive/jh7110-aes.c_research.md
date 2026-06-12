# Research: sources/linux/drivers/crypto/starfive/jh7110-aes.c

## Purpose
This file implements the StarFive JH7110 AES acceleration layer. It provides Linux crypto engine-backed skcipher support for ECB/CBC/CTR and AEAD support for GCM/CCM, manages fallback transforms for unsupported layouts or tricky semantics, and drives the hardware through direct register programming plus DMA FIFO transfers.

## Important APIs and Data Structures
- `struct starfive_cryp_ctx`, `struct starfive_cryp_dev`, and `struct starfive_cryp_request_ctx` from `jh7110-cryp.h` carry transform keys, device state, and per-request register/SG scratch.
- Hardware helpers: `starfive_aes_wait_busy()`, `starfive_aes_wait_keydone()`, `starfive_aes_wait_gcmdone()`, `starfive_aes_write_key()`, `starfive_aes_write_iv()`, `starfive_aes_write_nonce()`, `starfive_aes_get_iv()`.
- Request setup and completion: `starfive_aes_hw_init()`, `starfive_aes_finish_req()`, `starfive_aes_read_authtag()`.
- AEAD AAD handling: `starfive_aes_gcm_write_adata()` and `starfive_aes_ccm_write_adata()`.
- DMA path: `starfive_aes_dma_init()`, `starfive_aes_dma_xfer()`, `starfive_aes_map_sg()`.
- Engine callbacks: `starfive_aes_do_one_req()` for skcipher and `starfive_aes_aead_do_one_req()` for AEAD.
- Fallback and policy checks: `starfive_aes_check_unaligned()`, `starfive_aes_do_fallback()`, `starfive_aes_aead_do_fallback()`, `starfive_aes_ccm_check_iv()`.
- Registration: `starfive_aes_register_algs()` and `starfive_aes_unregister_algs()`.

## Control Flow
TFM initialization (`starfive_aes_*_init_tfm()`) finds the shared device, allocates an appropriate software fallback transform (`aes-lib`, `ccm_base`, `gcm_base` variants), and expands request-context size to hold both StarFive state and fallback request storage.

Skcipher requests enter through mode wrappers like `starfive_aes_cbc_encrypt()` and flow into `starfive_aes_crypt()`. That function stores mode flags, enforces block-size rules for ECB/CBC, and routes unaligned SG layouts to software fallback. Otherwise it queues the request on the crypto engine. `starfive_aes_do_one_req()` then captures request SGs, clears AEAD-specific lengths, runs `starfive_aes_hw_init()`, initializes DMA, iterates SG fragments through `starfive_aes_map_sg()`, and finishes via `starfive_aes_finish_req()`.

AEAD requests follow `starfive_aes_aead_crypt()`, which contains extra policy: CCM decrypt always falls back, and any unaligned text/AAD layout falls back as well. `starfive_aes_aead_do_one_req()` slices off associated data with `scatterwalk_ffwd()`, copies AAD into a temporary linear buffer when present, preloads or validates tags for decrypt, initializes hardware, streams AAD through GCM or CCM-specific register paths, DMA-transfers the payload, then reads or verifies the authentication tag in `starfive_aes_finish_req()`.

Hardware initialization resets the AES CSR, selects key size/mode/direction, optionally enables side-channel mitigation bits, waits for key-load completion, sets AAD and message lengths for AEAD modes, and primes IV/nonce state. Completion updates chaining IVs for CBC/CTR and finalizes the correct async request type through the crypto engine.

## Dependencies
- Linux crypto engine framework for skcipher and AEAD engine registration.
- DMA engine APIs and scatterlist/scatterwalk helpers.
- AES/GCM/CCM crypto helper APIs for authsize and IV validation.
- StarFive hardware definitions from `jh7110-cryp.h`.
- A shared `starfive_cryp_dev` provisioned by `jh7110-cryp.c`.

## Integration Points
- Registers five algorithms: `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, `gcm(aes)`, and `ccm(aes)` with driver names `starfive-*`.
- Uses the device’s `crypto_engine`, DMA channels, and optional `side_chan` mitigation flag configured by the core driver.
- Depends on sibling hash/RSA code only indirectly through shared device/header definitions and shared module registration in the core probe path.
- Uses software fallback transforms based on generic library implementations, preserving compatibility for unsupported request shapes.

## Risks
- The driver relies heavily on SG alignment assumptions. Unaligned offsets or non-block-multiple interior segments trigger fallback; any missed case could produce DMA corruption.
- CCM decrypt is always forced to fallback because hardware tag verification cannot handle non-aligned text safely. That is a semantic and performance limitation worth preserving in future changes.
- `starfive_aes_dma_xfer()` temporarily overwrites `sg_dma_len()` for aligned transfers, which is efficient but fragile if reused outside the current narrow call pattern.
- AEAD code allocates and frees temporary AAD buffers per request; allocation failure directly aborts offload.
- Timeouts on key load, GCM processing, payload DMA, or tag generation return errors, but hardware recovery in this file is limited to register clear/reset sequencing.

## Test and Build Signals
- Build signals: algorithm arrays `skcipher_algs[]` and `aead_algs[]` are registered through `crypto_engine_register_skciphers()` and `crypto_engine_register_aeads()`.
- Runtime signals: timeouts are surfaced with `dev_err_probe()` messages for GCM/CCM AAD processing and tag generation.
- Validation signals: setkey checks enforce AES-128/192/256 only; GCM authsize uses `crypto_gcm_check_authsize()` and CCM authsize accepts only standard even tag sizes 4..16.
- Integration signal: all request paths ultimately finalize through the crypto engine, so engine-queue behavior and shared-device serialization are central to correctness.
