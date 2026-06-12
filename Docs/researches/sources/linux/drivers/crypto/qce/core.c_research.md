# Research: sources/linux/drivers/crypto/qce/core.c

## Purpose
Implements the Qualcomm Crypto Engine platform driver core: probe-time resource setup, queueing of async crypto requests, request dispatch to algorithm families, and deferred completion handling.

## Important APIs/Data Structures
- Static algorithm-family table `qce_ops[]`, populated conditionally with `skcipher_ops`, `ahash_ops`, and `aead_ops`.
- Queue/completion functions:
  - `qce_handle_queue()`
  - `qce_handle_request()`
  - `qce_req_done_work()`
  - `qce_async_request_enqueue()`
  - `qce_async_request_done()`
- Probe helpers:
  - `devm_qce_register_algs()`
  - `qce_unregister_algs()`
  - `qce_check_version()`
  - `qce_crypto_probe()`

## Control Flow
- Probe allocates `struct qce_device`, maps MMIO, sets DMA mask, enables optional clocks, acquires interconnect bandwidth, requests paired DMA channels, checks hardware version, initializes mutex/work item/queue, and registers available algorithm families.
- Algorithm entry points call `qce->async_req_enqueue`, which routes to `qce_handle_queue()`.
- `qce_handle_queue()` enqueues requests, refuses to dequeue while one is active, emits backlog notifications, and calls `qce_handle_request()` for the next request.
- `qce_handle_request()` dispatches by transform type to the matching `qce_algo_ops.async_req_handle`.
- On async completion, algorithm code calls `qce->async_req_done()`, which records the result and schedules `done_work`.
- `qce_req_done_work()` completes the active request, clears `qce->req`, and immediately starts the next queued request.

## Dependencies
- Uses Linux platform-driver infrastructure, clocks, DMA mapping, interconnect bandwidth control, and crypto queue APIs.
- Depends on `dma.c` for channel allocation and on each algorithm file for registration and per-request execution.

## Integration Points
- Matches `qcom,crypto-v5.1`, `qcom,crypto-v5.4`, and `qcom,qce` compatible strings.
- Exposes the shared queueing callbacks stored in `struct qce_device`.
- Serves as the only place where all algorithm families are registered and unregistered together.

## Risks
- The queue is single-active-request only; any handler that forgets to call `async_req_done` will stall the device permanently.
- Error unwinding in `devm_qce_register_algs()` uses `ops->unregister_algs(qce)` inside the rollback loop, which appears intended to call prior ops but reuses the current `ops` variable; that is a maintainability trap and potentially a bug if registration fails mid-sequence.
- `qce_check_version()` rejects v5.0 hardware entirely, so compatibility is explicit rather than graceful.

## Test/Build Signals
- Probe success proves clocks, DMA, interconnect, and algorithm registration all lined up.
- Runtime signal is orderly backlog handling and serialized completion across mixed algorithm families.
- Build configuration should be tested with each subset of optional algorithm families because `qce_ops[]` is compiled conditionally.
