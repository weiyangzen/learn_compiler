# Research: sources/linux/io_uring/zcrx.c

## Purpose
`zcrx.c` implements io_uring zero-copy receive support for TCP sockets. It registers a zero-copy RX interface queue, imports user memory or dma-buf backed receive areas, exposes a userspace refill ring, integrates that memory with the networking page-pool memory-provider API, emits extended CQEs that point at received buffers, and provides fallback copy paths for packet data that is not already backed by the registered provider.

## Important APIs/Data Structures
Key entry points are `io_register_zcrx()`, `io_unregister_zcrx()`, `io_terminate_zcrx()`, `io_zcrx_ctrl()`, `io_zcrx_get_region()`, and `io_zcrx_recv()`. Registration uses `struct io_uring_zcrx_ifq_reg`, `struct io_uring_zcrx_area_reg`, and `struct io_uring_region_desc` from the io_uring UAPI. Internally, `struct io_zcrx_ifq` owns a single `struct io_zcrx_area`, a refill queue `struct zcrx_rq`, netdev/device references, page-pool state, and refcounts. `struct io_zcrx_area` contains `net_iov` descriptors, a freelist, per-buffer userspace refcounts, and imported memory state in `struct io_zcrx_mem`.

## Control Flow
Registration validates capabilities, io_uring setup flags, reserved fields, region size, queue depth, and area alignment. It allocates an `io_zcrx_ifq`, creates the mmap-able refill ring, imports memory through either `io_import_umem()` or `io_import_dmabuf()`, populates `net_iov` DMA addresses when a net device is present, and optionally opens a netdev RX queue with `io_uring_pp_zc_ops`. Imported registrations reuse an exported anonymous `[zcrx]` file and publish the same IFQ under a new context id.

The provider path allocates network buffers through `io_pp_zc_alloc_netmems()`: it first consumes userspace-returned RQEs via `io_zcrx_ring_refill()`, then falls back to the area freelist. Received TCP data flows through `io_zcrx_recv()`, `io_zcrx_tcp_recvmsg()`, and `io_zcrx_recv_skb()`. Fragments backed by the same page-pool provider become zero-copy CQEs; skb head data or foreign fragments are copied into fallback `net_iov`s. Control operations flush returned buffers or export an IFQ fd.

## Dependencies
This file depends on io_uring core mapping/resource helpers, netdev queue APIs, page-pool memory providers, dma mapping and dma-buf APIs, TCP `tcp_read_sock()`, skb fragment helpers, anonymous inode file descriptors, and xarray storage in the ring context. It also relies on the local `zcrx.h`, `io_uring.h`, `kbuf.h`, `memmap.h`, and `rsrc.h` contracts.

## Integration Points
The net stack calls the registered `memory_provider_ops` to allocate, release, initialize, destroy, expose netlink state, and uninstall provider memory. io_uring mmap paths call `io_zcrx_get_region()` to expose the refill ring. recv operations use `io_zcrx_recv()` from the io_uring receive path. Userspace observes CQE32 or mixed CQEs with `struct io_uring_zcrx_cqe` offsets and returns buffers through the zcrx refill ring.

## Risks
The code has several high-risk lifetime boundaries: page-pool references versus userspace references, exported IFQ references versus owning ring teardown, netdev unregister/uninstall, and dma-buf mapping teardown. Incorrect RQE parsing can recycle a buffer still visible to userspace, so the code validates area id, offset, padding, and uses nospec masking. Fallback copy only works for kernel-readable, non-dma-buf memory. The path is TCP-specific and rejects sockets whose protocol receive op is not `tcp_recvmsg`.

## Test/Build Signals
Build coverage requires `CONFIG_IO_URING_ZCRX` plus networking, page-pool, and optional dma-buf configuration. Useful runtime signals are successful `io_register_zcrx()` with `IORING_SETUP_DEFER_TASKRUN` and CQE32/mixed CQEs, mmap of `IORING_MAP_OFF_ZCRX_REGION`, RX queue provider open/close, zcrx CQEs carrying offsets, successful RQE flush/export control ops, and teardown without leaked netdev/device/page references. Negative tests should cover invalid flags, unaligned memory, unsupported socket protocol, missing `CAP_NET_ADMIN`, malformed RQEs, dma-buf size mismatch, and no-device registration.
