# Research: sources/linux/drivers/remoteproc/remoteproc_virtio.c

## Purpose
This file bridges remoteproc firmware vdev resources to Linux virtio devices. It allocates/initializes vrings, registers virtio devices, handles virtqueue interrupts and notifications, and manages DMA/reserved-memory context for rproc-created platform child devices.

## Important APIs/Data Structures
The exported API is `rproc_vq_interrupt()`, used by platform mailbox/IRQ handlers. Internal key types are `struct rproc_vdev`, `struct rproc_vring`, `struct rproc_vdev_data`, `struct fw_rsc_vdev`, and `struct virtio_device`. `rproc_virtio_config_ops` implements virtio feature negotiation, config-space access, queue creation/deletion, status, and reset.

## Control Flow
The core creates `rproc-virtio` platform devices when it handles vdev resources. `rproc_virtio_probe()` copies DMA range information from the parent, makes the child DMA-capable, parses vrings, allocates vring resources through core helpers, registers the rvdev on the rproc, adds a subdevice, and takes a remoteproc device reference. When the remote processor starts, the subdevice start callback registers a virtio device. Virtio driver `find_vqs` calls `rp_find_vq()`, which finds the preallocated vring carveout, clears it, creates a split-ring virtqueue, stores the vring device address back into the resource table, and wires `rproc_virtio_notify()` as the kick path. Inbound platform notifications call `rproc_vq_interrupt()`, which looks up the notify ID in `rproc->notifyids` and dispatches `vring_interrupt()`.

## Dependencies
The file depends on virtio core, virtio ring, DMA mapping APIs, OF reserved memory, platform devices, krefs/device lifetime, and remoteproc core helpers for vring allocation and carveout lookup.

## Integration Points
`remoteproc_core.c` registers `rproc-virtio` devices from firmware resource tables and allocates notify IDs. Platform drivers call `rproc_vq_interrupt()` from mailbox callbacks. Virtio/rpmsg clients bind to the registered virtio devices. Reserved-memory carveouts named `vdevNbuffer` or `vdevNvringM` affect buffer and vring placement.

## Risks
The implementation is limited to the fixed `rvdev->vring` array size, effectively two vrings per vdev. Feature negotiation asserts that features fit in 32 bits with `BUG_ON()`. Resource table status, features, config, notify IDs, and vring addresses are mutated in place, so table pointer correctness is critical. DMA setup falls back in some reserved-memory cases, which may work but can hide DT mistakes until runtime message traffic fails.

## Test/Build Signals
Runtime signals include "registered virtio..." logs, rpmsg/virtio driver probing, mailbox kicks, notify ID allocation, and successful virtqueue interrupts. Failure signals include `.kick method not defined`, vring allocation errors, config out-of-bounds logs, and missing named carveouts.
