# Research: sources/linux/drivers/crypto/aspeed/aspeed-hace-crypto.c

## Purpose
Implements the symmetric cipher half of the Aspeed HACE accelerator. It exposes AES, DES, and 3DES skcipher algorithms through the crypto engine framework, prepares DMA or scatter-gather descriptors, tracks IV state, and uses software fallback when the AST2500 hardware cannot safely service a request.

## Important APIs/Data Structures
- `struct aspeed_engine_crypto` and `struct aspeed_cipher_ctx` from `aspeed-hace.h`: hold the active request, coherent context/data buffers, resume callback, key material, device pointer, and fallback skcipher transform.
- `struct aspeed_cipher_reqctx`: per-request mode bits, source/destination sg counts, and an embedded fallback request.
- `aspeed_crypto_need_fallback()` / `aspeed_crypto_do_fallback()`: AST2500-specific guardrails for zero-length or unaligned requests.
- `aspeed_hace_crypto_handle_queue()`, `aspeed_crypto_do_request()`, `aspeed_sk_complete()`: queueing and completion bridge for skcipher requests.
- `aspeed_sk_start()`, `aspeed_sk_transfer()`: AST2500 direct-buffer path that copies sg data into/out of the coherent DMA buffer.
- `aspeed_sk_start_sg()`, `aspeed_sk_transfer_sg()`: AST2600 scatter-gather path that emits `struct aspeed_sg_list` descriptors and unmaps DMA on completion.
- `aspeed_hace_skcipher_trigger()`: central hardware-programming routine that writes context, IV, key, and command bits before dispatch.
- Algorithm tables `aspeed_crypto_algs[]` and `aspeed_crypto_algs_g6[]`: register AES/DES/3DES ECB/CBC everywhere and CTR variants on AST2600.

## Control Flow
Transforms are created through `aspeed_crypto_cra_init()`, which binds the HACE device, selects `aspeed_hace_skcipher_trigger()` as the start callback, allocates a same-name fallback skcipher, and sizes request context for the embedded fallback request. Key setup validates DES keys or AES key length, stores expanded or raw keys depending on hardware generation, and mirrors the key into the fallback transform. Encrypt/decrypt entry points compute request command bits and enqueue through `aspeed_hace_crypto_handle_queue()`. The engine callback `aspeed_crypto_do_request()` stores the request in `hace_dev->crypto_engine`, marks the engine busy, and calls `ctx->start()`. `aspeed_hace_skcipher_trigger()` enables interrupts, counts source/destination sg entries, writes the context buffer address, copies IV and key into the coherent context image, then selects AST2500 buffered I/O or AST2600 sg-descriptor execution. Completion is interrupt-driven: the top-level HACE IRQ schedules the crypto tasklet, the tasklet invokes the current `resume` handler, data is copied or DMA is unmapped, IV state is updated from the context buffer for chaining modes, and `crypto_finalize_skcipher_request()` releases the request.

## Dependencies
- Shared Aspeed definitions from `aspeed-hace.h`, especially command bits, device structs, and DMA buffer sizing.
- Linux skcipher internals and crypto engine helpers.
- DES and AES validation/expansion helpers from `<crypto/des.h>` and `<crypto/aes.h>` transitively through the header.
- DMA mapping and scatterlist traversal APIs for direct and sg modes.
- HACE core driver in `aspeed-hace.c` for probe-time engine/tasklet/IRQ setup.

## Integration Points
- Registers kernel crypto algorithms such as `ecb(aes)`, `cbc(aes)`, `ecb(des)`, `cbc(des)`, `ecb(des3_ede)`, `cbc(des3_ede)`, and AST2600-only `ctr(...)` variants.
- Uses the shared `crypt_engine_crypto` object created by the HACE platform driver.
- Relies on the common HACE IRQ/tasklet mechanism; this file supplies only the crypto-side resume callbacks.
- Cooperates with same-name software algorithms via fallback allocation, preserving the public crypto API contract on unsupported request shapes.

## Risks
- AST2600 sg descriptor generation mutates DMA-visible descriptor memory and depends on accurate `sg_dma_len()` accounting; off-by-one handling around the final list entry could corrupt memory or truncate ciphertext.
- AST2500 fallback policy is intentionally narrow. If hardware limitations extend beyond zero-length and block alignment constraints, incorrect hardware execution could still occur.
- IV save/restore logic depends on context-buffer offsets differing between DES and AES; a wrong offset would break chained modes across request boundaries.
- Registration failure for individual algorithms only logs debug output, so partial capability exposure is possible without failing probe.

## Test/Build Signals
- Build signals come from successful compilation against crypto engine, skcipher, DMA-mapping, and scatterlist APIs.
- Runtime signals include `/proc/crypto` entries for the registered driver names and successful encryption/decryption across ECB/CBC/CTR modes on supported Aspeed SoCs.
- Error signals include `dma_map_sg()` warnings, invalid sg copy warnings, or fallbacks for AST2500 requests that violate alignment constraints.
