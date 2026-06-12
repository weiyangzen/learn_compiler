# Research: sources/linux/crypto/cryptd.c

## Purpose
Implements `cryptd`, a software asynchronous crypto wrapper that fronts synchronous skcipher, shash/ahash, and AEAD algorithms with per-CPU workqueue-backed request queues and Crypto API template instances.

## Important APIs/Data Structures
- Queueing: `struct cryptd_queue`, per-CPU `struct cryptd_cpu_queue`, `cryptd_enqueue_request()`, `cryptd_queue_worker()`.
- Template builders: `cryptd_create_skcipher()`, `cryptd_create_hash()`, `cryptd_create_aead()`, `cryptd_create()`.
- Per-type contexts: `cryptd_skcipher_ctx`, `cryptd_hash_ctx`, `cryptd_aead_ctx` and matching request contexts.
- Exported helpers: `cryptd_alloc_aead()`, `cryptd_aead_child()`, `cryptd_aead_queued()`, `cryptd_free_aead()`.

## Control Flow
Module init creates a per-CPU workqueue-backed queue and registers the `cryptd` template. Template creation rejects already-async children by adding `CRYPTO_ALG_ASYNC` to the selection mask, then wraps the chosen sync child with new async callbacks and request sizing.

Request submission for all three algorithm classes follows the same model: save the original completion callback/data into a private subrequest, replace the top-level callback with a cryptd trampoline, and enqueue the parent request onto the per-CPU queue. `cryptd_queue_worker()` dequeues one request, signals backlog progress with `-EINPROGRESS`, and completes the request with `0`, which triggers the trampoline to run the real synchronous child operation in workqueue context. Completion then restores original callbacks and manages reference counts for exported standalone `cryptd_aead` objects.

## Dependencies
- Crypto API template/spawn internals for skcipher, shash/ahash, and AEAD.
- Workqueues, per-CPU storage, local locks, and `crypto_queue`.

## Integration Points
- Registered as template `cryptd(...)`.
- Commonly used to provide async semantics to software crypto implementations or to offload crypto work from softirq context.
- Exported AEAD allocation helpers support direct subsystem use.

## Risks
- Callback rewriting and refcount-based lifetime management are subtle; misuse can lead to double-completion or use-after-free bugs.
- Queue depth is bounded by module parameter `cryptd_max_cpu_qlen`; saturation returns `-ENOSPC`.
- `cryptd_exit()` destroys the workqueue before unregistering the template, so orderly shutdown depends on no live queued work remaining.

## Test/Build Signals
- Module parameter logging announces configured queue depth.
- No dedicated self-test here; operational signals are queueing behavior and successful template registration.
- Module alias `cryptd`.
