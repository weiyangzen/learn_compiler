# Research: sources/linux/crypto/crypto_engine.c

## Purpose
Provides the generic crypto hardware engine framework used by drivers to queue async requests, pump them through a dedicated kthread worker, and register engine-backed AEAD, ahash, akcipher, kpp, or skcipher algorithms.

## Important APIs/Data Structures
- `struct crypto_engine_alg`: wraps a `crypto_alg` plus `struct crypto_engine_op`.
- Request flow helpers `crypto_transfer_*_request_to_engine()` and `crypto_finalize_*_request()`.
- Core scheduler `crypto_pump_requests()` and completion helper `crypto_finalize_request()`.
- Engine lifecycle: `crypto_engine_alloc_init_and_set()`, `crypto_engine_alloc_init()`, `crypto_engine_start()`, `crypto_engine_stop()`, `crypto_engine_exit()`.
- Registration helpers for each algorithm family.

## Control Flow
Drivers allocate an engine with `crypto_engine_alloc_init_and_set()`, which initializes a software queue, kthread worker, queue lock, and optional realtime scheduling. Requests are submitted through the exported `crypto_transfer_*` helpers, which enqueue onto the software queue and trigger the pump worker.

`crypto_pump_requests()` runs under the queue lock, refuses to start a new request if the engine is stopped or already busy without retry support, dequeues one request, marks backlog items with `-EINPROGRESS`, and calls the driver-supplied `do_one_request()` hook. If the driver returns `-ENOSPC` and retry support is enabled, the request is requeued at the head and pumping is retried later; other errors complete the request immediately. Drivers signal completion through `crypto_finalize_*_request()`, which clears `cur_req` when needed, completes the request in softirq context, and requeues the pump worker.

## Dependencies
- Crypto API async request/registration infrastructure.
- Kthread worker API, device-managed allocation, queue locking, and scheduling helpers.

## Integration Points
- Used by hardware crypto drivers that want standard software queueing and backpressure behavior.
- Registration wrappers verify that `do_one_request` exists before exposing algorithms.

## Risks
- Start/stop ordering matters: `crypto_engine_stop()` polls for up to about 10 seconds before giving up with `-EBUSY`.
- Retry-support and non-retry-support paths maintain different invariants around `cur_req`; driver misuse can wedge the pump.
- Drivers must finalize requests correctly or the engine remains busy indefinitely.

## Test/Build Signals
- No self-tests here; runtime behavior is validated through driver use.
- Successful engine algorithm registration and request completion are the practical signals.
