# Research: sources/linux/drivers/virtio/virtio_ring.c

## Purpose
This file implements the generic virtio vring/virtqueue data path used by virtio transports and device drivers. It creates split and packed virtqueues, maps driver buffers for device DMA, publishes descriptors to the device, retrieves used buffers, manages callback suppression, handles vring interrupts, supports queue reset/resize, and exposes transport feature filtering helpers.

## Important APIs/data structures
The central internal object is `struct vring_virtqueue`, which embeds the public `struct virtqueue` and tracks queue layout, feature-derived behavior, notification callback, DMA mapping state, free descriptor accounting, used-index state, and the split or packed ring union. Split queue state lives in `struct vring_virtqueue_split` with `struct vring`, shadow avail flags/indexes, descriptor state, descriptor extras, and queue DMA metadata. Packed queue state lives in `struct vring_virtqueue_packed` with descriptor, driver event, and device event rings plus wrap counters and DMA metadata. `struct virtqueue_ops` abstracts add/get/kick/callback/reset operations for four layouts: split, packed, split in-order, and packed in-order.

Exported APIs include `vring_create_virtqueue()`, `vring_create_virtqueue_map()`, `vring_new_virtqueue()`, `vring_del_virtqueue()`, `virtqueue_add_sgs()`, `virtqueue_add_outbuf()`, `virtqueue_add_inbuf()`, premapped variants, `virtqueue_get_buf_ctx()`, `virtqueue_kick_prepare()`, `virtqueue_notify()`, `virtqueue_kick()`, callback enable/disable/poll helpers, `vring_interrupt()`, queue address getters, `virtqueue_resize()`, `virtqueue_reset()`, DMA map/unmap/sync helpers, and `vring_transport_features()`.

## Control flow
Queue creation selects packed or split based on `VIRTIO_F_RING_PACKED`, allocates ring memory with either DMA-coherent mapping or page allocation, allocates descriptor state, initializes queue indices, then links the public queue into `vdev->vqs`. Buffer publication enters through the exported `virtqueue_add_*()` wrappers, counts or supplies scatterlist entries, then dispatches via `VIRTQUEUE_CALL()` to the active layout's add function. The add functions map each scatterlist segment, fill descriptors, optionally create indirect descriptor tables, update free counters, publish the head descriptor or avail index with memory barriers, and defer notification until `virtqueue_kick_prepare()`/`virtqueue_notify()`.

Used-buffer retrieval dispatches to split or packed get functions. They check device-published used state, validate descriptor ids, detach the descriptor chain, unmap DMA mappings, return the original token, and update event indices for future interrupts. Interrupt handling is intentionally small: `vring_interrupt()` checks for pending used buffers and invokes the queue callback. Reset and resize first ask the transport to disable/reset the queue, recycle unused tokens, reinitialize or replace ring memory, and re-enable the queue.

## Dependencies
The file depends on virtio core types, virtio config operations, virtio ring ABI definitions, DMA mapping APIs, scatterlists, memory barriers, KMSAN DMA annotations, list locking on `virtio_device`, and Xen detection for DMA quirk handling. It also depends on optional transport-provided `vdev->map` operations for nonstandard DMA maps.

## Integration points
Virtio transports call the create/new/delete functions to instantiate queues and provide a notify callback. Virtio device drivers call the `virtqueue_add_*()`, kick, get, callback, reset, resize, and DMA helper APIs. `virtio_vdpa.c` in this work item uses `vring_create_virtqueue_map()`, queue address getters, `vring_notification_data()`, `vring_interrupt()`, and `vring_transport_features()` to connect vDPA devices to virtio drivers.

## Risks
The implementation is highly sensitive to memory ordering, descriptor lifetime, DMA unmap correctness, and transport feature negotiation. Premapped buffers rely on callers supplying valid DMA addresses and lengths. Queue operations require serialization by callers except where explicitly documented. The file also contains duplicated statements in the sampled snapshot, such as a duplicated `virtqueue_reset_split(vq);` in the split resize error path; that is probably harmless but worth validating against upstream intent. Any change to in-order handling must preserve the `batch_last`, `last_used`, and wrap-counter invariants.

## Test/build signals
Build coverage comes from enabling virtio ring users and transports that select split, packed, in-order, indirect, event-index, access-platform, notification-data, reset, and resize paths. Runtime signals include successful virtio device probe, descriptor DMA mapping without DMA API warnings, absence of `BAD_RING`/broken queue messages, correct interrupt callbacks through `vring_interrupt()`, and successful queue reset or resize on transports implementing `disable_vq_and_reset` and `enable_vq_after_reset`.
