# Research: sources/linux/drivers/vhost/net.c

## Purpose
`net.c` implements the `/dev/vhost-net` misc device, a kernel-side virtio-net accelerator that connects guest virtqueues to host packet sockets, tun, or tap backends. It owns two virtqueues, RX and TX, and uses the generic vhost core for vring setup, eventfd notification, worker scheduling, memory translation, dirty logging, and IOTLB messaging.

## Important APIs/Data Structures
- `struct vhost_net` embeds `struct vhost_dev`, two `struct vhost_net_virtqueue` instances, socket polling state, TX zerocopy counters, and a page-frag cache.
- `struct vhost_net_virtqueue` wraps `struct vhost_virtqueue` with virtio-net header sizes, zerocopy tracking (`ubuf_info`, `ubufs`, `upend_idx`, `done_idx`), RX batching (`ptr_ring`, `vhost_net_buf`), and XDP batching.
- `VHOST_NET_VQ_RX`, `VHOST_NET_VQ_TX`, and `VHOST_NET_VQ_MAX` define the fixed two-queue layout.
- `vhost_net_open()` allocates per-file state and calls `vhost_dev_init()`.
- `vhost_net_ioctl()` handles vhost-net-specific ioctls (`VHOST_NET_SET_BACKEND`, feature negotiation, backend features, owner reset) and delegates generic device/vring ioctls to `vhost_dev_ioctl()` and `vhost_vring_ioctl()`.
- `vhost_net_set_backend()` binds or unbinds sockets to a queue and starts/stops vhost polling.
- `handle_tx()`, `handle_tx_copy()`, `handle_tx_zerocopy()`, and `handle_rx()` are the main packet movement paths.

## Control Flow
Open allocates `struct vhost_net`, a vq pointer array, RX batch storage, TX XDP batch storage, initializes queue callbacks (`handle_tx_kick`, `handle_rx_kick`), initializes the shared vhost device, and initializes socket pollers for TX `EPOLLOUT` and RX `EPOLLIN`.

Userspace first sets owner and vring state through generic vhost ioctls, negotiates features through `VHOST_SET_FEATURES` or `VHOST_SET_FEATURES_ARRAY`, and then attaches host backends with `VHOST_NET_SET_BACKEND`. Backend setup validates ownership and vring access, resolves `fd` to raw/tun/tap socket, allocates zerocopy ubuf state when supported, stops old polling, stores the new socket in `vq->private_data`, initializes vring access, starts new polling, and saves tap RX ring information for fast RX batching.

TX work drains guest descriptors, builds socket iterators, optionally uses zerocopy when feature/backend/state allow it, submits packets to the socket, and completes used buffers either immediately or through zerocopy callbacks. RX work consumes packets or XDP frames from the socket or tap ring, obtains guest receive buffers, copies/builds virtio-net headers, writes packet data into guest buffers, logs dirty pages when needed, and signals used buffers.

Release stops both queues, flushes outstanding work and zerocopy completions, stops and cleans the shared vhost device, drops socket references, synchronizes RCU callbacks, frees batching buffers and vq arrays, drains the page-frag cache, and frees the per-file state.

## Dependencies
- Shared vhost infrastructure from `vhost.c`/`vhost.h`: `vhost_dev_init`, `vhost_dev_set_owner`, `vhost_vring_ioctl`, `vhost_get_vq_desc`, `vhost_add_used*`, `vhost_poll_*`, `vhost_chr_*`, IOTLB and logging helpers.
- Kernel networking APIs: sockets, `sockfd_lookup`, tun/tap helpers, `ptr_ring`, skb arrays, XDP, virtio-net header definitions.
- Eventfd and poll APIs for guest kicks and call notifications.
- Optional zerocopy support depends on socket zerocopy capabilities and `experimental_zcopytx`.

## Integration Points
- Exposes misc device `vhost-net` with minor `VHOST_NET_MINOR`.
- Userspace control plane uses Linux vhost ioctls plus `VHOST_NET_SET_BACKEND`.
- Data plane integrates guest virtqueues with host socket files and tun/tap rings.
- Backend feature reporting includes `VHOST_BACKEND_F_IOTLB_MSG_V2`; feature negotiation includes vhost core features, virtio-net header support, mergeable RX buffers, access platform, ring reset, in-order, and UDP tunnel GSO bits.
- Read/write/poll file operations delegate to `vhost_chr_read_iter`, `vhost_chr_write_iter`, and `vhost_chr_poll` for IOTLB messages.

## Risks
- Locking order matters: device mutex wraps vq mutexes in backend/feature paths, and zerocopy ubuf state has additional lifetime and RCU constraints.
- Zerocopy completion encodes internal DMA state in used-buffer length fields, so regressions can corrupt completion ordering or leak outstanding DMA references.
- RX batching through tap `ptr_ring` requires unconsuming packets on stop/error to avoid packet loss or leaks.
- Feature changes alter virtio-net header sizes; mismatched `vhost_hlen`/`sock_hlen` can break packet framing.
- Backend replacement must flush old socket callbacks before dropping file/socket references.
- IOTLB or dirty logging failures surface during descriptor translation and can stall queues until userspace resolves misses.

## Test/Build Signals
- Compile coverage comes from enabling the vhost-net driver and networking/tun/tap dependencies in a kernel build.
- Runtime smoke tests should open `/dev/vhost-net`, set owner, set memory table/vrings, attach tun/tap backends, negotiate features, and pass traffic in both RX and TX directions.
- Zerocopy needs separate stress coverage with `experimental_zcopytx=1`, backend zerocopy support, outstanding completion pressure, backend replacement, and release/reset while DMA is pending.
- Migration/logging paths need tests with `VHOST_F_LOG_ALL` and IOTLB/access-platform enabled to exercise read/write IOTLB message handling.
