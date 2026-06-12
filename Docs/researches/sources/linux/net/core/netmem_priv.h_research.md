# Research: sources/linux/net/core/netmem_priv.h

## Purpose
`netmem_priv.h` defines private inline helpers for storing and retrieving page-pool metadata and DMA-index metadata in `netmem_ref` backing descriptors.

## Important APIs/Data Structures
- `netmem_get_pp_magic()` returns page-pool magic bits with DMA-index bits masked out.
- `netmem_is_pp()` tests whether a `netmem_ref` is page-pool owned by checking `PageNetpp`.
- `netmem_set_pp()` stores a `struct page_pool *` in the netmem descriptor.
- `netmem_set_dma_addr()` stores the DMA address field.
- `netmem_get_dma_index()` extracts the encoded DMA index from `pp_magic`.
- `netmem_set_dma_index()` combines page-pool magic bits with an encoded DMA index.
- `PP_DMA_INDEX_MASK`, `PP_DMA_INDEX_SHIFT`, and `NET_IOV` define encoding and type-tag behavior.

## Control Flow
The helpers are direct accessors. `netmem_is_pp()` clears the `NET_IOV` tag and casts to `struct page` because the relevant flag offset is currently shared between `struct page` and `struct net_iov`. DMA-index helpers warn and return harmless values if called on `net_iov` references, because the xarray DMA-index mechanism is for pages.

## Dependencies
This header depends on netmem conversion helpers such as `netmem_to_nmdesc()`, type tests such as `netmem_is_net_iov()`, page flag helpers, and page-pool DMA-index constants defined by the page-pool/netmem headers included before it.

## Integration Points
`page_pool.c` uses these helpers to mark pool ownership, clear ownership, set DMA addresses, and maintain xarray DMA indices. `page_pool_priv.h` wraps `netmem_set_dma_addr()` to support compressed 64-bit DMA addresses on 32-bit platforms.

## Risks
The comments explicitly call out a fragile layout assumption: `page_type` offset sharing between `struct page` and `struct net_iov`. If that layout changes, unconditional casts after clearing `NET_IOV` become unsafe. DMA-index setters rely on preserving page-pool magic bits; incorrect masks or shifts would break DMA unmap tracking.

## Test/Build Signals
Build signals come from page-pool users compiling with `netmem_ref` and `net_iov` support. Runtime signals include `WARN_ON_ONCE(netmem_is_net_iov(netmem))` from DMA-index misuse and page-pool ownership invariants in allocation/recycling paths.
