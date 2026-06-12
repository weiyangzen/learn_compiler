# Research: sources/linux/drivers/char/hw_random/virtio-rng.c

## Purpose
Implements the virtio RNG frontend used by guests to obtain entropy from a host-provided virtqueue. It keeps one in-flight input buffer, copies available data to callers, and handles device remove/freeze/restore safely.

## Important APIs/Data Structures
- `struct virtrng_info`: hwrng instance, virtqueue pointer, per-device name/index, removal flags, completion, available-data cursors, and DMA buffer.
- `request_entropy()`: posts one input buffer to the virtqueue.
- `random_recv_done()`: completion callback that records returned byte count.
- `virtio_read()`: serves already-buffered data and optionally waits for a completion if `wait` is true.

## Control Flow
- `probe_common()` allocates state, assigns a unique index via `ida_alloc()`, sets up the hwrng struct, finds the single virtqueue, marks the virtio device ready, and immediately posts an entropy request.
- `virtio_read()` first copies any already-available data. If more is needed and `wait` is true, it waits on `have_data`, then copies and reposts the buffer when exhausted.
- `virtrng_scan()` performs the actual `hwrng_register()` after generic probing; `remove_common()` handles unregister/reset/vq deletion/freeing.
- PM freeze/restore tears the device down and reprobes it, with `hwrng_removed` guarding reads during re-registration.

## Dependencies
- Virtio core, virtqueue API, scatterlists, DMA-coherent buffer annotations, hwrng core, IDA allocator.

## Integration Points
- `virtio_driver` for `VIRTIO_ID_RNG`.
- Supplies entropy to the kernel from a host/transport-defined backend rather than local hardware.

## Risks
- Availability depends on a single always-reposted buffer; bugs in host notification or virtqueue completion stall reads.
- `virtio_read()` uses `buf + read` arithmetic on `void *`, relying on compiler behavior accepted in kernel builds.
- Host-controlled entropy quality is opaque to this driver.

## Test/Build Signals
- Successful operation requires one virtqueue named `"input"` and functioning virtio callbacks.
- Remove/restore paths are explicit and are the main areas to validate for races with blocking reads.
