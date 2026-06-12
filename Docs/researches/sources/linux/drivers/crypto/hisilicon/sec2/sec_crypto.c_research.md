# Research: sources/linux/drivers/crypto/hisilicon/sec2/sec_crypto.c

## Purpose
This file is the SEC2 crypto offload layer that binds HiSilicon SEC queue pairs to the Linux crypto API. It implements asynchronous `skcipher` and `aead` operations, manages per-context hardware queues and DMA resources, builds SEC submission queue entries for BD type 2 and BD type 3 hardware, handles completions, and falls back to software when requests or capabilities do not fit the hardware path.

## Important APIs/Data Structures
- `sec_register_to_crypto()` and `sec_unregister_from_crypto()` register and unregister the exposed `skcipher` and `aead` algorithms based on the device algorithm bitmap read from the SEC capability tables.
- `struct sec_ctx` is the per-transform state used across cipher and AEAD paths. It owns queue-pair contexts, DMA key buffers, fallback transforms, and the active `sec_req_op` vtable.
- `struct sec_qp_ctx` packages one hardware queue pair with request ID allocation, DMA resource pools, request pointer tables, and per-queue locks.
- `struct sec_req` is the per-request object stored in the crypto request context. It carries DMA mappings, buffer selection state, BD images, request callbacks, and references back to the parent context.
- `struct sec_req_op` abstracts per-algorithm/per-hardware differences: map buffers, populate IV state, fill descriptors, send to hardware, and handle completion callbacks.
- Algorithm tables `sec_skciphers[]` and `sec_aeads[]` define the crypto API surface, including supported names such as `cbc(aes)`, `xts(sm4)`, `ccm(aes)`, and `authenc(hmac(sha256),cbc(aes))`.

## Control Flow
- Transform setup starts in `sec_skcipher_ctx_init()` or the AEAD init helpers. They call `sec_ctx_base_init()` to allocate queue pairs via `sec_create_qps()`, create per-queue contexts, allocate SGL pools and coherent DMA backing for IV, MAC, and optional pbuf storage, then choose BD type 2 or 3 operations based on hardware version.
- Key setup flows through `sec_skcipher_setkey()` or `sec_aead_setkey()`. These validate key formats, program SEC-specific key length/mode state, copy key material into coherent DMA buffers, and synchronize fallback transforms.
- Runtime submission starts in `sec_skcipher_crypto()` or `sec_aead_crypto()`. These validate lengths, IV constraints, auth sizes, and hardware applicability, then either enter the software fallback path or dispatch through `ctx->req_op->process`.
- `sec_process()` allocates a request ID, maps the request data into either per-request coherent pbufs or hardware SGLs, fills the BD, optionally updates IV state for decrypt paths, and sends the SQE with retry or backlog behavior.
- Completion arrives through `sec_req_cb()` for BD type 2 or `sec_req_cb3()` for BD type 3. Both parse completion status, validate done/flag/ICV state, unmap DMA resources, invoke the algorithm-specific callback, and drain backlog requests.
- Error handling is intentionally degradable. If parameter checks fail in a hardware-specific way, if hardware submission fails, or if fallback is forced for unsupported sizes or XTS key modes, the code runs `sec_skcipher_soft_crypto()` or `sec_aead_soft_crypto()` instead of failing the request outright.

## Dependencies
- Linux crypto core APIs: `crypto_register_skcipher`, `crypto_register_aead`, request context sizing helpers, fallback transform allocation, AEAD authenc key extraction, and digest helpers for HMAC key shortening.
- Queue manager APIs from the HiSilicon accelerator stack: `hisi_qp_send`, queue allocation through `sec_create_qps()` indirectly, backlog lists, and completion callback registration.
- DMA and scatterlist services: `dma_alloc_coherent`, `dma_map_single`, `dma_map_sg`, `sg_copy_to_buffer`, `sg_pcopy_to_buffer`, and the shared HiSilicon SGL helper layer in `sgl.c`.
- Device capability and version data supplied by the SEC main driver through `struct sec_dev`, `qm->ver`, and algorithm bitmaps from `sec_main.c`.

## Integration Points
- Integrates upward with the Linux crypto API as async `skcipher` and `aead` drivers.
- Integrates sideways with `sec_main.c` for queue provisioning, algorithm bitmap lookup through `sec_get_alg_bitmap()`, and device lifetime via `hisi_qm_alg_register()`.
- Integrates with `sec_crypto.h` for BD layouts, enums, and status parsing structures.
- Integrates with `sgl.c` through `hisi_acc_create_sgl_pool()`, `hisi_acc_sg_buf_map_to_hw_sgl()`, and `hisi_acc_sg_buf_unmap()` for non-pbuf SG traffic.
- Uses software fallback algorithms as a compatibility and robustness layer, so SEC registration does not imply every request is guaranteed to execute on hardware.

## Risks
- The file relies on a large amount of request-shape-dependent branching around pbufs, SGLs, in-place versus out-of-place requests, and BD version differences; subtle regressions can easily break DMA unmapping symmetry or IV handling.
- `sec_request_init()` always returns `0` even if all request ID allocations fail, leaving correctness dependent on downstream assumptions about `req_id` and selected `qp_ctx`.
- AEAD validation distinguishes between hard failures and fallback-worthy failures with `need_fallback`; changing these checks can accidentally convert compatibility cases into visible errors.
- CBC/CTR IV updates happen both before send on decrypt and after completion on encrypt. Any mismatch between buffer mapping and `sec_update_iv()` source selection will corrupt chained request behavior.
- Security-sensitive material is stored in coherent DMA buffers. Cleanup exists, but any future early-return path must preserve the explicit zeroization and free ordering.

## Test/Build Signals
- Build registration is indirect: this file is part of the SEC2 driver object selected by the SEC module build, and successful integration requires symbols from the queue manager and SEC core headers.
- Runtime success signals include algorithm registration succeeding in `sec_register_to_crypto()`, completions incrementing `recv_cnt`, and absence of `done_flag_cnt` or hardware completion errors.
- Failure signals include ratelimited device logs for descriptor status mismatches, AEAD ICV failures (`-EBADMSG`), queue send busy conditions, and fallback-only execution when queue pairs are absent or hardware constraints reject a request.

