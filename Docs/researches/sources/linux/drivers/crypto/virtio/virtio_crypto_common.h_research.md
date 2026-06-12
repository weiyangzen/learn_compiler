# Research: sources/linux/drivers/crypto/virtio/virtio_crypto_common.h

## Purpose
Defines the shared state and helper prototypes used across the VirtIO crypto driver’s core, manager, skcipher, and akcipher translation units.

## Important APIs/data structures
- `struct data_queue`: per-virtqueue runtime state with lock, queue name, crypto engine, and completion work item.
- `struct virtio_crypto`: device-wide state including config-derived capability masks, queue pointers, module/refcount metadata, and readiness status.
- `struct virtio_crypto_ctrl_request`: synchronous control-queue request container with completion.
- `struct virtio_crypto_request`: common per-data-queue request header used by both symmetric and asymmetric code paths.
- Prototypes for device-manager functions, algorithm registration, request cleanup, and control-queue submission.

## Control flow
The header defines the objects that carry runtime flow between files. Core probe fills `struct virtio_crypto`; manager code tracks instances and availability; algorithm files embed `struct virtio_crypto_request` in request-specific contexts and assign queue callbacks; control requests use `struct virtio_crypto_ctrl_request` for synchronous session setup/teardown.

## Dependencies
- VirtIO core interfaces and the VirtIO crypto UAPI.
- Linux crypto-engine, crypto, workqueue, interrupt, and locking APIs.

## Integration points
- Included by all VirtIO crypto implementation files in this subset.
- Establishes the interface boundary between queue/core logic and algorithm-specific request builders.

## Risks
- The header exposes a broad mutable `struct virtio_crypto`; correctness depends on all users agreeing on lifetime and locking rules.
- Capability bitfields are split across low/high masks, so callers must interpret algorithm numbers consistently.
- `virtio_crypto_get_current_node()` uses CPU-to-node affinity heuristics; selection quality depends on NUMA configuration accuracy.

## Test/build signals
- Main signal is compile-time consistency across all VirtIO crypto objects.
- Runtime issues here would manifest as session setup failures, queue misuse, or algorithm registration mismatches rather than any local test output.
