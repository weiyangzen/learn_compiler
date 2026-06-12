# Research: sources/linux/drivers/rpmsg/virtio_rpmsg_bus.c

## Purpose
This file implements the virtio transport for the rpmsg bus. It allocates shared DMA buffers, manages RX/TX virtqueues, creates rpmsg channels and endpoints, routes inbound messages by endpoint address, and optionally supports rpmsg name service and control devices.

## Important APIs and data structures
The core transport state is `struct virtproc_info`, which stores the virtio device, RX/TX virtqueues, buffer pools, endpoint IDR, locks, and send wait queue. `struct rpmsg_hdr` is the fixed message header. `struct virtio_rpmsg_channel` wraps `struct rpmsg_device` with a backpointer to `virtproc_info`. Endpoint ops implement destroy, send, sendto, trysend, trysendto, poll, and get_mtu. Device ops implement channel create/release, endpoint create, and name-service create/destroy announcements.

## Control flow
Probe allocates transport state, finds input and output virtqueues, sizes the fixed buffer pool, allocates coherent memory, posts RX buffers to the input queue, registers a control device, optionally registers a name-service device, marks the virtio device ready, and notifies the remote. TX obtains an unused or recycled send buffer, optionally waits up to 15 seconds, fills `rpmsg_hdr`, queues it to the output virtqueue, and kicks. RX callbacks drain used RX buffers, validate message length, find the destination endpoint in the IDR, invoke its callback under `cb_lock`, then repost the buffer. Remove resets virtio, unregisters child devices, destroys endpoints IDR, deletes queues, frees coherent memory, and frees state.

## Dependencies
The file depends on virtio core APIs, DMA coherent allocation, scatterlists, IDR, rpmsg core internals, name-service helpers, byte-order helpers, wait queues, and Linux device model support.

## Integration points
It registers a `virtio_driver` for `VIRTIO_ID_RPMSG`. It exposes the generic rpmsg bus by registering `struct rpmsg_device` children. Name service is enabled through feature bit `VIRTIO_RPMSG_F_NS`; userspace control support is exposed via `rpmsg_ctrldev_register_device()`.

## Risks
The transport uses fixed 512-byte buffers, so payload MTU is `buf_size - sizeof(struct rpmsg_hdr)`. Buffer recycling is simple and can lose a TX buffer on `virtqueue_add_outbuf()` failure, as noted in the code. Address routing depends on correct IDR lifecycle and endpoint reference counting. RX length validation is critical because the remote controls message headers. Blocking sends use a fixed 15-second timeout.

## Test and build signals
Build requires virtio and rpmsg support. Runtime signals include successful virtio probe, "rpmsg host is online", `/dev/rpmsg_ctrlN` creation, optional `rpmsg_ns` binding, channel creation from name-service announcements, correct MTU reporting, working send/receive, and sender wakeups from TX completion callbacks.
