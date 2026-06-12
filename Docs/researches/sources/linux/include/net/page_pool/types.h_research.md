# Research: sources/linux/include/net/page_pool/types.h

## Purpose
Defines the core page_pool types, flags, parameters, statistics, allocation cache, memory-provider parameters, and `struct page_pool` layout.

## Important APIs/Data Structures
`PP_FLAG_*`, `struct page_pool_params`, stats structs, `struct pp_alloc_cache`, `struct pp_memory_provider_params`, `struct page_pool`, and creation/destruction/update APIs.

Source inventory: 19 structs, 1 enums, 0 callback typedefs, 9 macros, and 15 function declarations or inline helpers. Representative structs: `pp_alloc_cache`, `page_pool_params`, `device`, `napi_struct`, `net_device`, `page_pool_alloc_stats`, `page_pool_recycle_stats`, `page_pool_stats`, plus 11 more. Representative enums: `dma_data_direction`. Representative macros: `PP_FLAG_DMA_MAP`, `PP_FLAG_DMA_SYNC_DEV`, `PP_FLAG_SYSTEM_POOL`, `PP_FLAG_ALLOW_UNREADABLE_NETMEM`, `PP_FLAG_ALL`, `PP_DMA_INDEX_LIMIT`, `PP_ALLOC_CACHE_REFILL`, `PP_ALLOC_CACHE_SIZE`, `PAGE_POOL_FRAG_GROUP_ALIGN`. Representative functions/helpers: `page_pool_alloc_pages`, `page_pool_alloc_netmems`, `page_pool_alloc_frag`, `page_pool_alloc_frag_netmem`, `page_pool_create`, `page_pool_create_percpu`, `page_pool_enable_direct_recycling`, `page_pool_disable_direct_recycling`, `page_pool_destroy`, `page_pool_use_xdp_mem`, plus 5 more.

## Control Flow
The type layout separates fast path parameters, fragment state, allocation cache, recycle ring, DMA xarray, optional stats, provider state, and slow/control-plane metadata. Implementation code uses these fields to allocate and recycle pages with minimal cache-line traffic.

## Dependencies
The header includes `<linux/dma-direction.h>`, `<linux/ptr_ring.h>`, `<linux/types.h>`, `<linux/xarray.h>`, `<net/netmem.h>`. Its include guard is `_NET_PAGE_POOL_TYPES_H`. Conditional build behavior is present through `CONFIG_`, `#ifdef`, `#if `.

## Integration Points
Shared by page_pool helpers, netmem, XDP memory registration, NIC drivers, NAPI RX queues, netlink/ethtool stats, DMA mapping, and optional memory providers.

## Risks
Cacheline grouping and fast/slow field placement are intentional performance contracts. Flag combinations, queue index requirements for unreadable netmem, and page_pool lifetime refcounts must not be flattened or reordered casually.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/page_pool/types.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
