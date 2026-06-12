# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_algs_send.c

## Purpose
Implements the shared request-submission policy for QAT crypto and compression operations, including retry-based direct submission and backlog-based deferral when hardware rings are full or nearly full.

## Important APIs/data structures
Main routines are `qat_alg_send_message()`, `qat_alg_send_backlog()`, and internal helpers `qat_alg_send_message_retry()`, `qat_alg_try_enqueue()`, and `qat_alg_send_message_maybacklog()`. The code operates on `struct qat_alg_req` and `struct qat_instance_backlog` declared in `qat_algs_send.h`.

## Control flow
If the caller allows backlog (`CRYPTO_TFM_REQ_MAY_BACKLOG`), `qat_alg_send_message()` takes the may-backlog path: it first tries fast-path enqueue if no backlog exists and the ring is not nearly full, otherwise it adds the request to the backlog list under lock and returns `-EBUSY`. If backlog is not allowed, it retries `adf_send_message()` up to `ADF_MAX_RETRIES` times and converts persistent `-EAGAIN` into `-ENOSPC`. Completions call `qat_alg_send_backlog()`, which drains queued requests until the hardware ring fills again.

## Dependencies
Depends on `adf_transport.h` for actual ring submission and on Linux crypto flags and request completion helpers.

## Integration points
Used by symmetric crypto, asymmetric crypto, and compression code through their per-request `struct qat_alg_req` embedding. It is the common choke point between service-specific request builders and the transport layer.

## Risks
Backlog semantics are subtle because `-EBUSY` means queued, while `-EINPROGRESS` means sent. The fast-path double-check pattern intentionally races less by retrying under the backlog lock, but any caller assuming FIFO hardware submission rather than FIFO backlog insertion could be surprised.

## Test/build signals
Build signals are minimal. Runtime signals are stable behavior under ring pressure: allowed-backlog callers should queue and later complete, while no-backlog callers should see `-ENOSPC` only after bounded retries.
