# Research: sources/linux/drivers/crypto/talitos.c

## Purpose
Implements the Freescale Talitos SEC platform driver, including device reset/probe logic, DMA descriptor submission, interrupt-driven completion, RNG hookup, and Linux crypto API registration for AEAD, skcipher, and ahash algorithms backed by SEC1/SEC2 hardware.

## Important APIs/Data Structures
- `talitos_submit()`: pushes a prepared `struct talitos_desc` into a per-channel hardware FIFO and records the completion callback in `struct talitos_request`.
- `flush_channel()`, `talitos_error()`, and the generated interrupt/tasklet handlers: drain completed requests, surface hardware errors, and recover channels or the full device.
- `talitos_edesc_alloc()`: allocates `struct talitos_edesc`, which extends the hardware descriptor with scatter/gather link tables, optional SEC1 bounce buffers, ICV staging, and chained hash descriptors.
- `struct talitos_ctx`: per-transform state carrying device pointer, assigned channel, descriptor template, DMA-mapped key material, and key sizing split for AEAD/HMAC cases.
- `struct talitos_ahash_req_ctx`: per-request hash state with buffered partial blocks, exported hardware context, SEC1 chunking state, and work item used when large SEC1 requests must be continued in software.
- `driver_algs[]` plus `talitos_alg_alloc()`: template-based catalog that instantiates the supported authenc, block cipher, digest, and HMAC algorithms according to hardware capabilities and feature flags.

## Control Flow
- Probe starts in `talitos_probe()`: map registers, read device-tree capability masks, derive SEC generation feature bits, request IRQs, initialize tasklets and per-channel software FIFOs, set the DMA mask, and call `init_device()`.
- After initialization, `talitos_probe()` optionally registers the hardware RNG and iterates `driver_algs[]`; each candidate is filtered by `hw_supports()`, specialized by `talitos_alg_alloc()`, and registered with the crypto core.
- Request paths build a `struct talitos_edesc`, map key/IV/scatterlist state into descriptor pointers, and submit via `talitos_submit()`. AEAD uses `ipsec_esp()`, skcipher uses `common_nonsnoop()`, and ahash uses `ahash_process_req_one()` plus `common_nonsnoop_hash()`.
- Completion IRQs acknowledge status in generated `talitos1_interrupt_*` or `talitos2_interrupt_*` handlers, schedule tasklets for done events, and route error cases through `talitos_error()`.
- Done tasklets call `flush_channel()`, which checks descriptor done bits, unmaps DMA state, advances the ring buffer, and invokes the stored completion callback outside the channel lock.
- Hash requests have extra sequencing: `ahash_init*()` initializes or software-seeds context, `ahash_update/final/finup` set `last_request`, and SEC1 overlength requests are resumed from `sec1_ahash_process_remaining()` until all chunks complete.

## Dependencies
- Linux platform/OF plumbing: `platform_driver`, device-tree properties, `irq_of_parse_and_map()`, and MMIO helpers.
- DMA and scatter/gather APIs: `dma_map_single`, `dma_map_sg`, `sg_*`, `scatterwalk_ffwd`, and cache-sync helpers.
- Crypto framework APIs for `aead`, `skcipher`, `ahash`, `authenc`, HMAC key extraction, and algorithm registration/unregistration.
- Tasklets, workqueues, atomics, and spinlocks for concurrency around request rings and SEC1 hash continuation.
- Register layout and descriptor encoding from `talitos.h`.

## Integration Points
- Publishes many `/proc/crypto` algorithms such as `authenc(hmac(...),cbc(...))`, `ecb/cbc/ctr` for AES/DES/3DES, and digest/HMAC variants for MD5/SHA1/SHA2.
- Hooks the Talitos RNG into the kernel hwrng framework when the execution-unit mask exposes RNG support.
- Consumes device-tree compatibility strings (`fsl,sec1.0`, `fsl,sec2.0`, `fsl,sec2.1`, `fsl,sec3.0`) plus capability properties to tailor descriptors and workarounds.
- Uses per-transform `cra_init` hooks to bind crypto transforms to a selected SEC channel and to DMA-map keys on demand.

## Risks
- The file mixes SEC1 and SEC2 behavior extensively; wrong feature detection changes descriptor format, interrupt polarity, and recovery behavior.
- DMA bookkeeping is subtle: failure paths must unmap descriptor buffers, SG tables, IV buffers, and optional chained descriptors in the right order.
- Hashing has several hardware workarounds: SEC1 cannot hash empty messages normally, and SHA-224 may need software-initialized state; regressions here can silently corrupt digests.
- Error recovery can reset one channel or the whole engine; misclassification risks dropping queued crypto work or leaving stale requests in the software ring.
- Algorithm registration is capability-driven, so incorrect device-tree masks can expose unsupported algorithms or suppress working ones.

## Test/Build Signals
- Build signals are strong because this file depends on many crypto core interfaces, descriptor macros, and platform APIs; missing struct fields or API drift will fail compilation quickly.
- Runtime signals come from probe logs (`hwrng`, algorithm registration messages), interrupt error diagnostics (`CCPSR`, `DESCBUF`, execution-unit ISR dumps), and functional crypto self-tests exercising AEAD, skcipher, digest, and HMAC operations.
