# Research: sources/linux/include/net/xsk_buff_pool.h

## Purpose
This header defines AF_XDP buffer-pool internals shared by AF_XDP core, XDP core, and zero-copy drivers. It manages UMEM-backed `xdp_buff` objects, DMA pages, free lists, fill/completion queues, descriptor addressing, and metadata.

## Important APIs/Data Structures
- `struct xdp_buff_xsk` embeds `struct xdp_buff`, driver-private callback storage, DMA addresses, pool pointer, and fragment list node.
- `struct xsk_dma_map` tracks DMA page mappings per device/netdev with refcounting and RTNL-protected list membership.
- `struct xsk_buff_pool` stores device/netdev, queues, UMEM, free heads, DMA pages, chunk geometry, frame lengths, metadata length, wakeup flags, locks, and allocation lists.
- `xp_*` APIs create/assign/destroy pools, map/unmap DMA, allocate/free buffers, translate raw addresses, attach RX queue info, and manage pool references and XSK membership.

## Control Flow
AF_XDP setup creates a pool for UMEM, assigns it to a device queue, maps UMEM pages for DMA, and allocates TX descriptors. Driver RX paths allocate `xdp_buff_xsk` heads from the pool and initialize data/DMA pointers from UMEM addresses. TX paths translate userspace descriptors to data/DMA contexts. Completion or drop paths return buffers to free lists, and teardown clears device association and releases references.

## Dependencies
The header depends on IF_XDP UAPI, DMA mapping, BPF, XDP core, pages, queues, netdevices, refcounts, lists, workqueues, and UMEM geometry flags such as unaligned addressing and scatter-gather.

## Integration Points
It underlies `xdp_sock_drv.h`, AF_XDP socket bind/unbind, zero-copy driver RX/TX, shared UMEM, page/DMA mapping, and TX metadata access.

## Risks
Address extraction differs for aligned and unaligned UMEM, and descriptors can cross non-contiguous pages. DMA page flags reuse low address bits, so masking must be consistent. Pool lifetime spans sockets, netdevices, and drivers. The header contains an apparent duplicate `static inline void xp_release...` declaration in this source snapshot, which is a compile signal if not guarded elsewhere.

## Test/Build Signals
Build should include AF_XDP core and zero-copy driver users. Runtime tests should cover pool assignment, shared UMEM, DMA map reference reuse, aligned/unaligned descriptors, non-contiguous page rejection, allocation/free batches, metadata lookup, and device teardown while sockets exist.
