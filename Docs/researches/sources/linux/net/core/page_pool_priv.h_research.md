# Research: sources/linux/net/core/page_pool_priv.h

## Purpose
`page_pool_priv.h` provides private declarations and inline helpers shared by page-pool implementation files. It connects core pool allocation/recycling code with user-visible listing and memory-provider validation.

## Important APIs/Data Structures
- `extern struct mutex page_pools_lock` declares the global lock protecting user-visible page-pool lists and ids.
- `page_pool_inflight()` reports held minus released pool references.
- `page_pool_list()`, `page_pool_detached()`, and `page_pool_unlist()` maintain netlink-visible page-pool registry state.
- `page_pool_set_dma_addr_netmem()` stores a DMA address in a `netmem_ref`, with compression support for 32-bit architectures carrying 64-bit DMA addresses.
- `page_pool_set_dma_addr()` wraps the netmem form for `struct page`.
- `page_pool_set_pp_info()`, `page_pool_clear_pp_info()`, and `page_pool_check_memory_provider()` are declared when `CONFIG_PAGE_POOL` is enabled and stubbed otherwise.

## Control Flow
Most content is declarative. The DMA-address helper either shifts page-aligned DMA addresses before storing them on constrained architectures and verifies decompression, or stores the address directly. The `CONFIG_PAGE_POOL` block ensures callers can compile even when page-pool support is disabled.

## Dependencies
The header depends on `<net/page_pool/helpers.h>` and private `netmem_priv.h`. It assumes DMA address accessors and page/netmem conversions are available from included page-pool helper headers.

## Integration Points
`page_pool.c` uses the DMA-address helper during DMA map/unmap paths and calls the registry functions around create/destroy. `page_pool_user.c` implements the registry functions and memory-provider checks. `netdev_rx_queue.c` calls `page_pool_check_memory_provider()` during RX queue reconfiguration.

## Risks
DMA-address compression relies on page alignment; failure causes page-pool DMA map failure. Stubs under `!CONFIG_PAGE_POOL` make callers compile but turn ownership operations into no-ops, so code must be guarded by appropriate config expectations. The shared `page_pools_lock` creates ordering constraints with RTNL and netdevice locks.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_PAGE_POOL`. Runtime signals include DMA map rejection when compressed DMA addresses cannot be represented and correct global registry behavior around pool creation, detach, and unlist.
