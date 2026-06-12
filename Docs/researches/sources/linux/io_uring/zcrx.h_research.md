# Research: sources/linux/io_uring/zcrx.h

## Purpose
`zcrx.h` is the local interface for io_uring zero-copy receive support. It defines the in-kernel state shared between registration, memory-provider, mmap, and receive paths, plus the conditional public function prototypes used by the rest of io_uring.

## Important APIs/Data Structures
`ZCRX_SUPPORTED_REG_FLAGS` permits `ZCRX_REG_IMPORT` and `ZCRX_REG_NODEV`; `ZCRX_FEATURES` currently advertises `ZCRX_FEATURE_RX_PAGE_SIZE`. `struct io_zcrx_mem` records imported receive memory, including size, dma-buf status, pinned pages, scatter-gather tables, accounting pages, and dma-buf attachment handles. `struct io_zcrx_area` couples a `net_iov_area` with one IFQ, per-buffer user refs, a freelist, mapping state, area id, and memory ownership. `struct zcrx_rq` describes the userspace refill queue ring and cached head. `struct io_zcrx_ifq` is the main registered interface queue object: it owns one area, RX buffer size shift, memory accounting identity, refill ring, netdev/DMA device references, refcounts, page-pool lock, and mapped region.

The exported functions are `io_zcrx_ctrl()`, `io_register_zcrx()`, `io_unregister_zcrx()`, `io_terminate_zcrx()`, `io_zcrx_recv()`, `io_zcrx_get_region()`, `io_recvzc()`, and `io_recvzc_prep()`.

## Control Flow
When `CONFIG_IO_URING_ZCRX` is enabled, the prototypes bind the io_uring registration, recv, mmap, and control code to the zcrx implementation. When disabled, inline stubs return `-EOPNOTSUPP` or `NULL` while preserving call-site compilation. That lets generic io_uring code call the same helpers without conditional code around each use.

## Dependencies
The header depends on io_uring internal type definitions, dma-buf declarations, socket types, page-pool types, and netdevice tracker definitions. Its structures also intentionally expose `io_mapped_region`, `io_ring_ctx`, `io_kiocb`, `socket`, and UAPI structs by pointer rather than requiring all implementation details in the header.

## Integration Points
io_uring registration code uses `io_register_zcrx()` and teardown uses `io_terminate_zcrx()` followed by `io_unregister_zcrx()`. mmap lookup uses `io_zcrx_get_region()`. recv preparation/execution uses `io_recvzc_prep()`, `io_recvzc()`, and then `io_zcrx_recv()` once a registered IFQ and socket are available. Network page-pool callbacks refer back to `io_zcrx_ifq` and `io_zcrx_area` fields defined here.

## Risks
The header is a cross-subsystem contract: field layout changes affect io_uring, page-pool, and netdev code in `zcrx.c`. Refcount distinction is important: `refs` controls object lifetime, while `user_refs` counts userspace-facing registrations/exports. `kern_readable` must match memory type because fallback copy cannot read dma-buf memory through pinned kernel pages. `pp_lock` is documented as also protecting page-pool/net configuration and may be taken deeper in the networking stack.

## Test/Build Signals
Compile signals include successful builds with `CONFIG_IO_URING_ZCRX=y` and with it disabled, proving both real declarations and stubs satisfy callers. API-level tests should confirm disabled builds return `-EOPNOTSUPP`, enabled builds expose zcrx registration, mmap region lookup returns a mapped region for valid ids, and teardown paths can call terminate/unregister even when no zcrx context is installed.
