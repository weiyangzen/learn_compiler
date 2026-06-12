# Research: sources/linux/include/net/xdp_sock_drv.h

## Purpose
This header is the driver-facing AF_XDP zero-copy support API. It wraps XSK buffer-pool internals into allocation, DMA, descriptor, fragment, metadata, and wakeup helpers usable by network drivers.

## Important APIs/Data Structures
- `XDP_UMEM_MIN_CHUNK_SHIFT`, `XDP_UMEM_MIN_CHUNK_SIZE`, and `NETDEV_XDP_ACT_XSK` describe minimum UMEM geometry and supported XDP actions.
- `struct xsk_cb_desc` describes driver-private control-buffer copy operations.
- Helpers expose TX descriptor peek/release/completion, pool lookup by queue, need-wakeup flags, pool geometry, RX queue binding, DMA map/unmap, XDP buffer allocation/free, fragment list operations, raw data/DMA lookup, TX metadata validation/access, and DMA sync.

## Control Flow
A zero-copy-capable driver obtains an `xsk_buff_pool` for a device queue, maps UMEM pages for DMA, allocates XDP buffers from the fill ring, posts RX packets, peeks TX descriptors, translates userspace addresses to DMA/data pointers, submits packets, completes TX entries, and toggles need-wakeup state. Multi-buffer helpers attach and release fragments via the pool's temporary list.

## Dependencies
The header depends on `net/xdp_sock.h`, `net/xsk_buff_pool.h`, AF_XDP descriptor/metadata UAPI, DMA APIs, XDP fragment helpers, and `CONFIG_XDP_SOCKETS`.

## Integration Points
Network drivers include this file to implement AF_XDP zero-copy RX/TX. It integrates with XDP feature advertisement, UMEM DMA mapping, xsk queues, and TX metadata offload hooks.

## Risks
Address-to-DMA translation must respect aligned versus unaligned UMEM and non-contiguous pages. Multi-buffer fragment list handling can leak buffers if EOP/error paths are wrong. The active branch contains an apparent duplicate `static inline void xsk_buff_set_size...` declaration, which would be a compile-time issue if this source is built unchanged. Disabled stubs can hide missing feature guards in drivers.

## Test/Build Signals
Build should cover AF_XDP enabled and disabled. Runtime tests should cover zero-copy bind, RX allocation batches, TX descriptor completion, need-wakeup, DMA map/unmap failure, unaligned UMEM, multi-buffer packets, TX metadata flags, and device reset cleanup.
