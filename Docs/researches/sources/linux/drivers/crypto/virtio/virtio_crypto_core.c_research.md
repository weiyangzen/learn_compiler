# Research: sources/linux/drivers/crypto/virtio/virtio_crypto_core.c

## Purpose
Implements the main VirtIO crypto device driver: queue discovery, config-space capability reads, crypto-engine allocation, status-driven algorithm startup/shutdown, suspend/resume, and VirtIO driver registration.

## Important APIs/data structures
- `virtio_crypto_ctrl_vq_request()`: synchronous control-queue transport for session create/destroy operations.
- `virtcrypto_find_vqs()` / `virtcrypto_init_vqs()`: allocate data-queue structures, discover VirtIO queues, and attach per-queue crypto engines and work items.
- `virtcrypto_update_status()`: reads `struct virtio_crypto_config.status` and starts/stops algorithm registration around `VIRTIO_CRYPTO_S_HW_READY`.
- `virtcrypto_probe()` / `virtcrypto_remove()` / `virtcrypto_restore()`: lifecycle entry points.
- `virtio_crypto_driver`: VirtIO registration block.

## Control flow
Probe validates modern VirtIO support and config access, reads host-advertised queue counts and capability bitmasks, adds the device to the manager, initializes control/data virtqueues, starts one crypto engine per data queue, marks the device ready, and then reacts to the current hardware-ready bit by registering algorithms. Data-queue interrupts schedule `done_work`, which drains completed requests and invokes algorithm-specific callbacks. Config changes reschedule status reconciliation, while remove/freeze paths cancel work, free unused requests, stop algorithms, tear down engines, and delete queues.

## Dependencies
- VirtIO core and config interfaces.
- Crypto engine subsystem.
- Device manager and algorithm units declared in `virtio_crypto_common.h`.

## Integration points
- Provides the control-queue request primitive used by skcipher and akcipher session code.
- Owns the per-queue crypto engines used to run request builders.
- Registers the module via `module_virtio_driver(virtio_crypto_driver)`.

## Risks
- Algorithm registration is tied to the hardware-ready status bit, so host misreporting can flap driver availability.
- Multiqueue support allocates one engine per queue, but individual algorithm code in this subset still defaults to queue 0 for requests.
- Cleanup must coordinate queued work, detached buffers, engines, and manager state; ordering bugs would leak requests or callbacks.

## Test/build signals
- Build signal is successful linkage as the `virtio_crypto` driver.
- Runtime signal is successful probe, queue creation, and “Accelerator device is ready” transition followed by algorithm registration.
- PM hooks (`freeze`/`restore`) provide additional integration surfaces but no dedicated tests in this file.
