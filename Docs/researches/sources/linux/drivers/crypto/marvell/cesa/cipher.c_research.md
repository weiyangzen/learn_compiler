# Research: sources/linux/drivers/crypto/marvell/cesa/cipher.c

## Purpose
This file implements the CESA asynchronous skcipher algorithms for DES, 3DES, and AES in ECB and CBC modes. It builds either standard SRAM-driven requests or TDMA-backed DMA chains, manages key/IV programming, and exposes the algorithm registration objects consumed by the platform core.

## Important APIs / Data Structures
- Context types `mv_cesa_des_ctx`, `mv_cesa_des3_ctx`, and `mv_cesa_aes_ctx` store expanded or validated keys plus the shared `mv_cesa_ctx` base.
- `mv_cesa_skcipher_req` and `mv_cesa_skcipher_std_req` carry per-request engine, DMA-chain, and chunk-offset state.
- Request lifecycle helpers include `mv_cesa_skcipher_req_init()`, `prepare()`, `step()`, `process()`, `complete()`, and `cleanup()`.
- Algorithm entry points such as `mv_cesa_ecb_aes_encrypt()` and `mv_cesa_cbc_des3_ede_decrypt()` build operation templates and queue them.
- Exported `struct skcipher_alg` objects define the crypto API registration contract.

## Control Flow
Crypto API requests enter one of the mode-specific encrypt/decrypt functions, which populate an `mv_cesa_op_ctx` template with direction, mode, key, and IV. `mv_cesa_skcipher_req_init()` validates block alignment and SG shape, then chooses the DMA or standard path depending on TDMA availability. Standard requests copy one SRAM-sized chunk into engine SRAM, launch the accelerator, and copy the result back on each interrupt until `cryptlen` is consumed. DMA requests map SG lists, build TDMA chains with operation descriptors, launch dummy and data-transfer descriptors, and let generic DMA processing drive completion. Both paths update the caller IV with the final engine state.

## Dependencies
- AES and DES key helpers from the crypto core.
- Shared engine, TDMA, and descriptor infrastructure from `cesa.h`.
- Platform-global `cesa_dev` and generic queue/interrupt handling in `cesa.c`.

## Integration Points
- Supplies the skcipher algorithms registered by `mv_cesa_add_algs()` in `cesa.c`.
- Shares DMA and standard-request mechanics with the hash side through common CESA abstractions.

## Risks
- DMA mapping/unmapping and TDMA cleanup must stay perfectly paired or requests leak resources.
- Block-size alignment and SG length validation are critical because hardware only processes block-aligned cipher lengths.
- The file updates IVs from either SRAM or the last DMA op context, so any descriptor-layout drift affects chaining semantics.

## Test / Build Signals
- Built into `marvell-cesa.o` when CESA is enabled.
- Strong validation includes ECB/CBC encrypt/decrypt for DES, 3DES, and AES across in-place and out-of-place SG requests, plus long requests that exceed SRAM payload size.
- TDMA-capable and non-TDMA hardware should both be exercised because the file contains separate execution paths.
