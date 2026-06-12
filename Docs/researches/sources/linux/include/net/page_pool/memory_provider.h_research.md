# Research: sources/linux/include/net/page_pool/memory_provider.h

## Purpose
Declares the memory-provider extension points that let a page pool obtain and recycle netmem from non-default backing providers.

## Important APIs/Data Structures
`struct memory_provider_ops`, `net_mp_niov_set_dma_addr`, `net_mp_niov_set_page_pool`, `netif_mp_open_rxq`, `netif_mp_close_rxq`, and `net_mp_netmem_place_in_cache`.

Source inventory: 4 structs, 0 enums, 0 callback typedefs, 0 macros, and 6 function declarations or inline helpers. Representative structs: `netdev_rx_queue`, `netlink_ext_ack`, `sk_buff`, `memory_provider_ops`. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `net_mp_niov_set_dma_addr`, `net_mp_niov_set_page_pool`, `net_mp_niov_clear_page_pool`, `netif_mp_open_rxq`, `netif_mp_close_rxq`, `net_mp_netmem_place_in_cache`.

## Control Flow
A netdevice RX queue opens a provider, the provider allocates/releases `netmem_ref` objects for the pool, and close/shutdown returns provider-private state. The cache helper allows provider-backed netmem to re-enter the page_pool fast path.

## Dependencies
The header includes `<net/netmem.h>`, `<net/page_pool/types.h>`. Its include guard is `_NET_PAGE_POOL_MEMORY_PROVIDER_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Hooks into `page_pool` parameters, netdev RX queue setup, net_iov backed memory, and drivers that support unreadable or provider-specific packet memory.

## Risks
Provider lifetime is tied to RX queue and page_pool lifetime. DMA address and page_pool ownership markers must be updated consistently or recycled memory may be returned to the wrong provider.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/page_pool/memory_provider.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
