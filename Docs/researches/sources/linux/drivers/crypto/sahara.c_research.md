# Research: sources/linux/drivers/crypto/sahara.c

## Purpose
This file implements the Freescale/NXP SAHARA hardware crypto driver for i.MX27/i.MX53-class SoCs. It uses the Linux crypto engine framework to offload AES ECB/CBC and SHA hashing to the SAHARA descriptor engine, while using software fallback for AES key sizes unsupported by the hardware.

## Important APIs and Data Structures
- `struct sahara_dev`: central device state with MMIO base, clocks, completion, current context, DMA-coherent descriptors/links, SG pointers, and `crypto_engine`.
- `struct sahara_ctx`: per-AES transform state holding key material and fallback skcipher.
- `struct sahara_aes_reqctx`: request-local AES mode bits, decrypt IV backup, and embedded fallback request.
- `struct sahara_sha_reqctx`: request-local hash state for buffered partial blocks, saved context, chained SGs, and digest sizing.
- Descriptor builders: `sahara_hw_descriptor_create()`, `sahara_sha_hw_links_create()`, `sahara_sha_hw_data_descriptor_create()`, `sahara_sha_hw_context_descriptor_create()`.
- Execution paths: `sahara_aes_process()`, `sahara_sha_process()`, and `sahara_do_one_request()`.
- IRQ and lifecycle: `sahara_irq_handler()`, `sahara_probe()`, `sahara_remove()`, `sahara_register_algs()`, `sahara_unregister_algs()`.

## Control Flow
Probe allocates the device object, maps registers, requests the IRQ, enables `ipg` and `ahb` clocks, allocates DMA-coherent descriptor/link/key/IV/context memory, initializes the crypto engine, reads and validates the hardware version, resets the engine into batch mode, programs control throttling/maxburst, and registers the algorithm sets supported by that version.

AES requests enter through `sahara_aes_ecb_encrypt()/decrypt()` or `sahara_aes_cbc_encrypt()/decrypt()`, which call `sahara_aes_crypt()`. If the key size is not 128 bits, the path diverts to `sahara_aes_fallback()`. Otherwise the request is queued on the crypto engine. `sahara_aes_process()` copies IV state into coherent memory, captures the trailing ciphertext block for CBC decrypt IV restoration, builds a two-descriptor chain, writes the descriptor address register, waits for IRQ completion, unmaps SGs, and updates the crypto API IV buffer.

Hash requests use streaming semantics. `sahara_sha_init()` sets digest/mode state, `sahara_sha_update()/final()/finup()/digest()` queue engine work, and `sahara_sha_prepare_request()` handles partial-block buffering between updates. `sahara_sha_process()` either emits an initial data descriptor or restores prior MDHA context plus a new data descriptor, starts the hardware, waits for completion, copies the saved context back into the request state, and copies the final digest to `req->result` on the last step.

`sahara_irq_handler()` clears interrupt/error bits, decodes status for diagnostics, and completes the shared `dma_completion` once the engine leaves BUSY state.

## Dependencies
- Linux crypto engine framework for both skcipher and ahash registration/queuing.
- DMA mapping APIs for SGs and DMA-coherent buffer allocation APIs (`dmam_alloc_coherent`).
- Platform clock, IRQ, and DT frameworks.
- Crypto core for fallback skcipher allocation and standard SHA/AES constants.

## Integration Points
- Registers `ecb(aes)` and `cbc(aes)` as engine-backed skcipher algorithms.
- Registers SHA1 on version 3 hardware and SHA256 on version 4+ hardware through separate `ahash_engine_alg` tables.
- Uses DT compatibles `"fsl,imx53-sahara"` and `"fsl,imx27-sahara"` to validate hardware generation.
- Depends on a single global device pointer `dev_ptr`, so request dispatch assumes only one active SAHARA instance.

## Risks
- Like several older accelerator drivers, it is effectively singleton-based through `dev_ptr`, which limits multi-instance robustness.
- AES hardware only supports 128-bit keys; 192/256-bit keys always incur software fallback, which can surprise performance expectations.
- Descriptor/link counts are fixed (`SAHARA_MAX_HW_DESC = 2`, `SAHARA_MAX_HW_LINK = 20`); large or fragmented SG chains can exceed link capacity in the hash path.
- Timeout handling returns errors after waiting one second, but local recovery is limited to the earlier probe-time reset/control programming.
- Hash streaming correctness depends on careful management of `buf`, `rembuf`, `context`, and `first/last` flags across update/final boundaries.

## Test and Build Signals
- Build signals: `module_platform_driver(sahara_driver)` plus `sahara_dt_ids` show this is the platform entrypoint for SAHARA.
- Registration signals: `sahara_register_algs()` conditionally registers SHA256 only when hardware version exceeds v3.
- Runtime signals: verbose error/status decode helpers (`sahara_decode_error()`, `sahara_decode_status()`) and descriptor dump helpers provide strong diagnostic hooks.
- Error signals: non-block-multiple AES requests return `-EINVAL`, unsupported hardware versions return `-ENODEV`, descriptor build failures propagate errors, and AES/SHA waits report `-ETIMEDOUT`.
