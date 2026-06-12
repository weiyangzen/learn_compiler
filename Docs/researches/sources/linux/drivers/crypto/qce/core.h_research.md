# Research: sources/linux/drivers/crypto/qce/core.h

## Purpose
Defines the QCE core device structure and the algorithm-ops interface that per-family drivers use to register algorithms and handle queued async requests.

## Important APIs/Data Structures
- `struct qce_device`: owns the crypto request queue, mutex, work item, active request/result, MMIO base, clocks, interconnect path, DMA resources, burst size, pipe-pair ID, and queue callbacks.
- `struct qce_algo_ops`: per-family vtable with `type`, `register_algs`, `unregister_algs`, and `async_req_handle`.

## Control Flow
- `core.c` instantiates one `qce_device` per platform instance, fills callback pointers, and loops over available `qce_algo_ops` providers.
- Algorithm files expose one `qce_algo_ops` object each; `core.c` dispatches queued requests by comparing `crypto_tfm_alg_type()` with `ops->type`.

## Dependencies
- Includes mutex/workqueue support and `dma.h` for `struct qce_dma_data`.
- Depends on Linux clock, device, and crypto queue types from including sources.

## Integration Points
- Shared by `core.c`, `common.c`, and all algorithm modules.
- The callback pointers `async_req_enqueue` and `async_req_done` let algorithm modules re-enter the shared queue/completion machinery without duplicating it.

## Risks
- The `qce_device` request queue is single-active-request oriented; misuse of `req` or callback ordering would corrupt concurrency.
- The ops interface assumes per-family request handlers are non-overlapping by crypto algorithm type.

## Test/Build Signals
- Build signal is that each algorithm file exports a correctly typed `qce_algo_ops`.
- Runtime signal is that enqueue/completion works uniformly across skcipher, ahash, and AEAD families.
