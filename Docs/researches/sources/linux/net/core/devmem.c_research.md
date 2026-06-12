# Research: sources/linux/net/core/devmem.c

## Purpose
`devmem.c` implements dma-buf backed device-memory support for networking. It binds user-provided dma-bufs to a network device, exposes page-sized chunks as `net_iov` objects, installs the binding as a page-pool memory provider on RX queues, and supports TX lookup of dma-buf-backed `net_iov` objects by virtual offset.

## Important APIs/data structures
- Global `net_devmem_dmabuf_bindings` is an xarray of active bindings keyed by generated IDs.
- `struct net_devmem_dmabuf_binding` tracks dma-buf, attachment, scatterlist table, owning device, gen_pool chunk allocator, bound RX queues, per-CPU refcount, TX vector, direction, and async unbind work.
- `struct dmabuf_genpool_chunk_owner` stores each DMA scatterlist chunk's `net_iov_area`, binding pointer, and base DMA address.
- Public helpers include `net_devmem_bind_dmabuf()`, `net_devmem_unbind_dmabuf()`, `net_devmem_bind_dmabuf_to_queue()`, `net_devmem_lookup_dmabuf()`, `net_devmem_alloc_dmabuf()`, `net_devmem_free_dmabuf()`, `net_devmem_get_binding()`, and `net_devmem_get_niov_at()`.
- `dmabuf_devmem_ops` implements page-pool memory-provider callbacks.

## Control flow
Binding begins by validating DMA capability, acquiring the dma-buf FD, allocating the binding, initializing `percpu_ref` and `bound_rxqs`, attaching and mapping the dma-buf for the requested direction, creating an optional TX vector, creating a page-sized gen_pool, and adding every aligned scatterlist DMA range as a pool chunk with initialized `net_iov` entries. The completed binding is inserted into the global xarray and the netlink socket private binding list.

RX queue installation calls `netif_mp_open_rxq()` with the dma-buf memory provider and records the queue in `bound_rxqs`. Unbind removes the binding from the global xarray, synchronizes networking readers, closes all bound RX queues, and kills the reference. Final release is deferred to workqueue context, where chunks, DMA mappings, attachments, references, xarrays, vectors, and the binding object are freed.

For TX, `net_devmem_get_binding()` looks up the binding, verifies it has a TX vector, rebuilds socket dst if necessary, and ensures the route device matches the binding device. `net_devmem_get_niov_at()` maps virtual dma-buf offsets to page-sized `net_iov` entries.

## Dependencies
The file depends on dma-buf, genalloc, netdevice queues/RX queues, page-pool memory provider internals, sockets/TCP, dst routes, tracepoints, `devmem.h`, `mp_dmabuf_devmem.h`, and `page_pool_priv.h`. It uses xarray, scatterlist DMA helpers, percpu refs, workqueues, mutexes, and RCU/synchronize_net.

## Integration points
It integrates netdev netlink binding state, page-pool allocation, RX queue memory-provider installation, socket TX path lookup, and dma-buf lifetime management. The memory-provider callbacks are consumed by page_pool, while netlink code can hold the user binding reference through `netdev_nl_sock`.

## Risks
Lifetime is complex: user refs, page-pool refs, TX skb refs, xarray lookup refs, and async final free must align. DMA scatterlist lengths and TX dma-buf size must be page aligned. The route-device check in `net_devmem_get_binding()` protects against using DMA addresses on the wrong device. Unbind must close every RX queue and wait for xarray readers before killing the ref. The gen_pool destroy path warns if chunks are still allocated.

## Test/build signals
This implementation is compiled when `CONFIG_NET_DEVMEM` enables the real APIs declared in `devmem.h`. There is no direct test in the listed files. Build coverage depends on dma-buf, page_pool memory-provider support, netdev queue APIs, and TCP/socket route integration.
