# Research: sources/linux/drivers/crypto/hisilicon/sec/sec_algs.c

## Purpose
`sec_algs.c` exposes the legacy HiSilicon SEC hardware as asynchronous Linux skcipher algorithms. It translates crypto API requests into SEC block descriptors, handles key setup and request splitting, and bridges queue completions back to the crypto layer.

## Important APIs/Data Structures
- `struct sec_c_alg_cfg` and `sec_c_alg_cfgs[]`: map logical cipher variants to SEC descriptor fields for algorithm, mode, key size, and width.
- `struct sec_alg_tfm_ctx`, `struct sec_request`, `struct sec_request_el` from `sec_drv.h`: per-transform context, whole crypto request state, and per-split hardware work item.
- `sec_alg_skcipher_setkey_*()` family: validate/set keys for AES, DES, 3DES, CTR, CBC, ECB, and XTS variants.
- `sec_alg_skcipher_crypto()`: the main request path that maps scatterlists, splits oversized requests, allocates hardware SGLs, and submits descriptors.
- `sec_skcipher_alg_callback()` and `sec_alg_callback()`: completion bridge from SEC queue responses back to skcipher completion.
- `sec_algs_register()` / `sec_algs_unregister()`: reference-counted crypto algorithm registration.

## Control Flow
- Transform setup starts in `sec_alg_skcipher_init()` or `sec_alg_skcipher_init_with_queue()`: allocate a hardware queue through `sec_queue_alloc_start_safe()`, set request context size, and optionally allocate a software FIFO for chaining modes.
- `setkey` handlers normalize algorithm-specific key selection, allocate DMA-coherent key storage if needed, copy the key, and prebuild a reusable descriptor template in `req_template`.
- Encrypt/decrypt requests enter `sec_alg_skcipher_crypto()`: compute split sizes up to `SEC_REQ_LIMIT`, DMA-map and optionally split source/destination scatterlists, map IV storage, clone the template into one `sec_request_el` per chunk, and build hardware SGL chains.
- Submission is serialized with `queue->queuelock`. Requests either go directly to hardware via `sec_send_request()`/`sec_queue_send()`, into a per-queue software FIFO for chaining-sensitive modes, or into the transform backlog if space is unavailable and backlog is allowed.
- Completion enters through `sec_alg_callback()` from the queue layer, then `sec_skcipher_alg_callback()` updates IV state for CBC/CTR chaining, drains software FIFO/backlog if space opened up, frees per-element SGL resources, unmaps DMA once all elements complete, and finishes the skcipher request.

## Dependencies
- Linux crypto API (`crypto_skcipher`, `skcipher_request`, DES/AES helpers, internal skcipher registration).
- Linux DMA mapping, DMA pools, scatterlist splitting, kfifo, mutex/list primitives.
- `sec_drv.h` queue APIs and descriptor/SG layout definitions.
- Underlying `sec_drv.c` queue engine for queue allocation, enqueueing, interrupt-driven completion, and queue-space checks.

## Integration Points
- Registers `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, `xts(aes)`, `ecb(des)`, `cbc(des)`, `cbc(des3_ede)`, and `ecb(des3_ede)` into the kernel crypto framework.
- Uses the SEC queue abstraction rather than touching MMIO directly, so all hardware access is funneled through `sec_drv.c`.
- Shares transform-level backlogs and queue-local software FIFOs to preserve IV chaining semantics across split or out-of-order hardware processing.

## Risks
- The queue admission condition around hardware space, software FIFO space, and backlog state is subtle; mistakes here can cause spurious `-EBUSY` or queue starvation.
- Chaining modes rely on correct IV propagation in the completion callback; CBC decrypt copies the last ciphertext block from output, while CTR increments the IV, so ordering bugs would corrupt later chunks.
- Request splitting assumes large requests can be decomposed cleanly into `SEC_REQ_LIMIT` chunks and that DMA-mapped scatterlists remain valid across the full async lifetime.
- Some algorithms are explicitly noted as untested in comments, notably DES ECB, increasing regression risk despite successful compilation.

## Test/Build Signals
- The static `sec_algs[]` table is the strongest build signal: only the listed skcipher algorithms are implemented here.
- `sec_algs_register()` keeps a global `active_devs` reference count, showing the crypto algorithms are registered once even if multiple SEC devices probe.
- Comments and code paths signal expected async behavior, DMA-backed keys, and scatterlist splitting, so meaningful validation requires crypto self-tests plus queue/interrupt exercise rather than compile-only checks.
