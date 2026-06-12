# Research: sources/linux/drivers/vhost/vhost.h

## Purpose
This header defines the shared in-kernel contract for vhost devices: worker scheduling, eventfd polling, virtqueue state, device ownership, IOTLB plumbing, dirty logging, and feature/endian helpers. It is consumed by concrete vhost backends such as vhost-vsock to expose userspace-controlled virtio rings to kernel transport code.

## Important APIs and Data Structures
Key structures are `struct vhost_work`, `struct vhost_worker`, `struct vhost_poll`, `struct vhost_virtqueue`, `struct vhost_msg_node`, and `struct vhost_dev`. `struct vhost_virtqueue` owns ring pointers, eventfds, per-queue mutex, feature bits, IOTLB pointers, log buffers, backend private data, endian state, and descriptor scratch arrays. `struct vhost_dev` groups virtqueues, owner mm, IOTLBs, worker xarray, message queues, scheduling weights, and backend feature handling.

The exported declarations cover device setup/cleanup (`vhost_dev_init`, `vhost_dev_set_owner`, `vhost_dev_cleanup`, `vhost_dev_stop`), ioctl dispatch (`vhost_dev_ioctl`, `vhost_vring_ioctl`, `vhost_worker_ioctl`), ring processing (`vhost_get_vq_desc`, `vhost_add_used`, `vhost_signal`, notify enable/disable), message queueing, IOTLB setup, and character-device read/write/poll helpers. Inline helpers manage backend private data, feature tests, and virtio endian conversions.

## Control Flow
Concrete vhost drivers allocate virtqueues, set each queue's `handle_kick`, call `vhost_dev_init`, then use generic ioctl and vring functions to bind eventfds, memory tables, features, and queue addresses. Runtime work is queued through `vhost_poll` and `vhost_work`; queue handlers pull descriptors, update used rings, optionally log writes, and signal userspace. Device shutdown clears backends, flushes workers, stops the device, and releases IOTLB/log/eventfd resources through implementations declared here.

## Dependencies
The header depends on Linux eventfd, poll, file, mm, uio, xarray-backed worker management via implementation files, virtio config/ring definitions, atomic operations, `linux/vhost_iotlb.h`, irq bypass, and unrolled feature helpers.

## Integration Points
It integrates UAPI `linux/vhost.h` ioctls with backend drivers, virtio ring format helpers, eventfd notification, optional vhost IOTLB translation, and `irq_bypass_producer` for acceleration paths. `VHOST_FEATURES` and `VHOST_FEATURES_U64` let backends compose supported feature masks.

## Risks
The central risks are lock ordering around `dev->mutex` and `vq->mutex`, stale backend pointers if drivers forget to clear them before teardown, endian mismatches for legacy rings, IOTLB/log access validation mistakes, and descriptor array bounds (`UIO_MAXIOV`, indirect buffers, log iovs). Backends must respect the documented mutex context for `vhost_vq_set_backend` and `vhost_vq_get_backend`.

## Test and Build Signals
Build coverage comes from any enabled vhost backend including `vhost_vsock`. Useful runtime signals are successful vhost ioctls, virtqueue kick processing, no `vq_err` eventfd/error paths, valid IOTLB feature negotiation, and correct suspend/release flushing without use-after-free reports.
