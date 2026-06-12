# Research: sources/linux/net/core/page_pool.c

## Purpose
`page_pool.c` implements the networking page-pool allocator and recycler. It provides fast RX-page allocation, DMA lifetime management, fragment allocation, page/netmem ownership marking, memory-provider integration, stats, and deferred destruction for pages still in flight.

## Important APIs/Data Structures
- `struct page_pool` stores fast parameters, slow parameters, allocation cache, recycle ring, DMA mapping xarray, fragment state, stats, memory-provider callbacks, and lifecycle counters.
- `page_pool_create_percpu()` and `page_pool_create()` allocate and register pools.
- `page_pool_alloc_netmems()` and `page_pool_alloc_pages()` allocate from the cache, recycle ring, memory provider, or page allocator.
- `page_pool_put_unrefed_netmem()`, `page_pool_put_unrefed_page()`, and `page_pool_put_netmem_bulk()` recycle or release returned netmems/pages.
- `page_pool_alloc_frag_netmem()` and `page_pool_alloc_frag()` allocate fragments from a biased fragment page.
- `page_pool_destroy()` disables direct recycling, drains fragments, releases cached/ring pages, and schedules deferred retries when inflight pages remain.
- `page_pool_get_stats()` and ethtool stats helpers expose allocation and recycling counters when `CONFIG_PAGE_POOL_STATS` is enabled.
- `net_mp_niov_set_dma_addr()`, `net_mp_niov_set_page_pool()`, and `net_mp_niov_clear_page_pool()` support memory-provider `net_iov` integration.

## Control Flow
Initialization validates flags, DMA direction, DMA sync requirements, ring size, stats allocation, and optional memory-provider setup. Allocation first tries the per-pool alloc cache, refills it from the recycle ring when NUMA-compatible, and then falls back to memory-provider allocation or bulk page allocation. Newly allocated pages are optionally DMA mapped, registered in the DMA xarray, marked as page-pool-owned, initialized for one fragment, and counted as held.

Return flow tests whether the netmem can be recycled: page refs must indicate page-pool ownership, or `net_iov` may be accepted. Recyclable entries are DMA-synced for device, optionally put directly into the allocation cache when NAPI-local, otherwise placed into the ptr_ring. Non-recyclable entries are unmapped/released and returned to the provider or page allocator. Bulk return groups by owning pool and uses the ring producer lock once per group.

Destroy flow scrubs allocation cache and ring, disables DMA sync before unmapping all tracked DMA entries, checks inflight counters, destroys immediately if zero, or detaches and schedules delayed retries until all pages return.

## Dependencies
The file depends on page allocator APIs, DMA mapping/sync APIs, ptr_ring, xarray, NAPI context tests, netmem helpers, page flags, XDP memory registration, tracepoints, stats configuration, `page_pool_user.c` listing functions, and memory-provider callbacks from `<net/page_pool/memory_provider.h>`.

## Integration Points
Drivers create page pools for RX queues and pass pages/netmems through RX, XDP, and recycle paths. `page_pool_user.c` registers pools for netlink visibility and unregister handling. `netdev_rx_queue.c` installs memory providers that page-pool init can consume when `PP_FLAG_ALLOW_UNREADABLE_NETMEM` is set. XDP memory registration increments the pool user count and records a disconnect callback.

## Risks
DMA lifetime is the highest-risk area: mapped pages must stay tracked until final release, `dma_sync` is disabled with RCU synchronization before scrub-time unmapping, and compressed DMA-address storage can fail on constrained architectures. Direct recycling is only safe in NAPI-local contexts; PREEMPT_RT disables that optimization. Inflight counters use serial-number arithmetic and can go negative if a driver returns pages incorrectly. Deferred destruction can stall when drivers leak pages, producing periodic warnings for invisible pools.

## Test/Build Signals
Build signals include exported allocation, return, destroy, direct-recycling, stats, and NUMA-update symbols. Runtime signals include page-pool tracepoints, ethtool stats values, WARNs for refcount or DMA-index invariants, successful pool listing through `page_pool_user.c`, deferred shutdown warnings, and absence of negative inflight counts under strict release.
