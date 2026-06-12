# Research: sources/linux/net/9p/trans_virtio.c

## Purpose
`trans_virtio.c` implements the default virtio transport for 9P. It discovers virtio 9P devices, exposes their mount tags, and sends 9P requests over a single virtqueue with optional zero-copy payload handling.

## Important APIs and Data Structures
`struct virtio_chan` is the per-device channel state. It tracks in-use state, the 9P client, virtio device and virtqueue, ring-space wait state, a channel waitqueue, maximum pinned zero-copy pages, scatterlist storage, and the mount tag.

The transport registers `p9_virtio_trans`, which includes normal `request`, `zc_request`, cancellation callbacks, and a max size derived from the virtqueue scatterlist capacity. `pack_sg_list()` and `pack_sg_list_p()` build scatterlists from linear buffers or page arrays.

## Control Flow
`p9_virtio_probe()` allocates a channel for each virtio 9P device, finds the request virtqueue, reads the required mount tag from config space, creates a `mount_tag` sysfs file, initializes ring wait state, marks the device ready, and links it into the global channel list.

`p9_virtio_create()` matches the mount source to a channel tag and marks the channel in use. `p9_virtio_request()` packs the transmit fcall and receive buffer into scatterlists, calls `virtqueue_add_sgs()`, waits for ring space on `-ENOSPC`, and kicks the virtqueue. `req_done()` drains completed virtqueue buffers and completes tagged requests through `p9_client_cb()`.

The zero-copy path maps user or kernel iterator pages with `p9_get_mapped_pages()`, adjusts request lengths when fewer bytes are pinned than requested, packs header and data scatterlists, waits for completion, handles short `RERROR` replies, and releases pinned pages.

## Dependencies
The file depends on virtio core and `virtio_9p` config structures, scatterlist helpers, wait queues, page pinning through `iov_iter_get_pages_alloc2()`, 9P common page-release helpers, sysfs, and 9P client request lifecycle functions.

## Integration Points
Virtio device discovery happens through `register_virtio_driver(&p9_virtio_drv)`. The 9P client sees this as the `virtio` transport, with `def = true`. The sysfs `mount_tag` attribute supports udev and user discovery of available channels.

## Risks
The channel is single-user and protected by a global mutex only at attach/detach time. Request submission relies on virtqueue callbacks to restore `ring_bufs_avail`. Zero-copy has extra risk around pinned-page accounting, partial iterator pinning, request reference release when a request is not kicked, and copying `RERROR` data back from user-buffer pages.

## Test and Build Signals
Build signals include virtio and 9P virtio transport support plus the `VIRTIO_ID_9P` device table. Runtime tests should include tag discovery through sysfs, mounting by tag, virtqueue full retry behavior, device removal while in use, normal and zero-copy read/write paths, interrupted waits, and malformed or error replies.
