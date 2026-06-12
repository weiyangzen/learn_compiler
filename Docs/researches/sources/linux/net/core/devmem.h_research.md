# Research: sources/linux/net/core/devmem.h

## Purpose
`devmem.h` declares the networking dma-buf device-memory binding interface and provides no-op or `-EOPNOTSUPP` stubs when `CONFIG_NET_DEVMEM` is disabled. It defines the binding object shared by netdev netlink, page-pool memory providers, RX queue binding, and TX dma-buf lookup code.

## Important APIs/data structures
- `struct net_devmem_dmabuf_binding` stores dma-buf attachment/mapping state, owning netdevice, gen_pool allocator, lock protecting `dev`, `percpu_ref`, active binding list node, bound RX queue xarray, unique ID, DMA direction, TX `net_iov` vector, and unbind work item.
- `struct dmabuf_genpool_chunk_owner` exists under `CONFIG_NET_DEVMEM` and associates a `net_iov_area` with a binding and base DMA address.
- Inline helpers map `net_iov` objects to chunk owners, bindings, binding IDs, and virtual offsets.
- Declared real APIs cover bind/unbind, lookup, RX queue binding, dma-buf allocation/free, net_iov ref get/put, socket binding lookup, and virtual-address to `net_iov` lookup.

## Control flow
The header itself only defines contracts. In enabled builds, callers bind a dma-buf to a device, optionally bind it to queues, allocate/free `net_iov` pages through the memory provider, and hold/release binding references through `percpu_ref`. In disabled builds, bind and lookup calls fail predictably while free/get/put calls become inert.

## Dependencies
It includes `net/netmem.h` and `net/netdev_netlink.h`, and forward-declares `struct netlink_ext_ack`. Enabled declarations rely on dma-buf, gen_pool, xarray, netdevice, socket, and page-pool concepts that are implemented in `devmem.c`.

## Integration points
This header is the shared contract between `devmem.c`, netdev netlink code, page-pool memory providers, RX queue management, and TX code that needs to translate dma-buf virtual offsets into `net_iov` objects.

## Risks
Callers must handle the disabled-config stubs correctly and must not assume non-null bindings or virtual addresses when `CONFIG_NET_DEVMEM` is off. In enabled builds, lifetime management is reference-counted and crosses user, queue, page-pool, and skb ownership; misuse of get/put helpers can free a binding too early or leak DMA mappings.

## Test/build signals
The header has explicit `CONFIG_NET_DEVMEM` build split. Disabled builds return `-EOPNOTSUPP`, `NULL`, or `0` from stubs, so compile coverage exists even when the feature is absent. No direct tests are listed.
