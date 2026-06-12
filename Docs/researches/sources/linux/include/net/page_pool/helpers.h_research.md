# Research: sources/linux/include/net/page_pool/helpers.h

## Purpose
Provides driver-facing inline helpers for allocating, fragmenting, recycling, DMA-syncing, and reference-managing memory from `struct page_pool`.

## Important APIs/Data Structures
`page_pool_dev_alloc_pages`, `page_pool_dev_alloc_frag`, `page_pool_alloc_netmem`, `page_pool_dev_alloc`, VA allocation helpers, fragment ref helpers, put/recycle helpers, DMA address/sync helpers, and page_pool refcount/NID helpers.

Source inventory: 2 structs, 0 enums, 0 callback typedefs, 1 macros, and 42 function declarations or inline helpers. Representative structs: `page_pool_stats`, `page`. Representative enums: none found in this header. Representative macros: `PAGE_POOL_32BIT_ARCH_WITH_64BIT_DMA`. Representative functions/helpers: `page_pool_ethtool_stats_get_count`, `page_pool_ethtool_stats_get_strings`, `page_pool_ethtool_stats_get`, `page_pool_get_stats`, `page_pool_dev_alloc_pages`, `page_pool_alloc_pages`, `page_pool_dev_alloc_frag`, `page_pool_alloc_frag`, `page_pool_alloc_netmem`, `page_pool_alloc_netmems`, plus 32 more.

## Control Flow
Drivers allocate pages or netmem from fast atomic paths, optionally split them into fragments, attach them to SKBs/XDP frames, and return them through page_pool put/recycle APIs that decide whether to cache, ring, DMA-sync, or release.

## Dependencies
The header includes `<linux/dma-mapping.h>`, `<net/page_pool/types.h>`, `<net/net_debug.h>`, `<net/netmem.h>`. Its include guard is `_NET_PAGE_POOL_HELPERS_H`. Conditional build behavior is present through `CONFIG_`, `#ifdef`.

## Integration Points
Hot-path API for NIC RX queues, XDP recycling, DMA-mapped page pools, unreadable netmem providers, ethtool/netlink stats, and NAPI-protected allocation caches.

## Risks
Fragment reference counts, DMA sync size rules, cache ownership, unreadable netmem checks, and 32-bit DMA-address handling are subtle. Incorrect use can double recycle memory, miss DMA syncs, or dereference unreadable memory.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/page_pool/helpers.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
