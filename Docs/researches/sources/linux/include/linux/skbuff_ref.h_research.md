# Research: sources/linux/include/linux/skbuff_ref.h

## Purpose
This header provides small reference-counting helpers for SKB paged fragments, separating fragment page/netmem reference management from the larger `skbuff.h` API.

## Important APIs/Data Structures
The important APIs are `__skb_frag_ref()`, `skb_frag_ref()`, `skb_page_unref()`, `__skb_frag_unref()`, `skb_frag_unref()`, and the external `napi_pp_put_page()`. They operate on `skb_frag_t`, `netmem_ref`, `struct sk_buff`, and `struct skb_shared_info` obtained through `skb_shinfo()`.

## Control Flow
Reference acquisition calls `get_netmem()` on the fragment's `netmem_ref`. Reference release first attempts page-pool recycling through `napi_pp_put_page()` when `CONFIG_PAGE_POOL` is enabled and the caller allows recycling; otherwise it falls back to `put_netmem()`. `skb_frag_unref()` skips ordinary fragment unref when the skb has managed zerocopy fragment references, because those references are owned by the zerocopy `ubuf_info` path instead of the skb fragment array.

## Dependencies
It includes `linux/skbuff.h` for `skb_frag_t`, `skb_shinfo()`, `skb_frag_netmem()`, and `skb_zcopy_managed()`. It depends on netmem reference helpers, optional page-pool support, and the `pp_recycle` flag in `struct sk_buff`.

## Integration Points
SKB free, clone, copy, and RX recycling paths include these helpers when dropping or taking references on paged packet data. Page-pool backed NIC drivers depend on the recycle path to return pages efficiently instead of always releasing them to the page allocator.

## Risks
Calling unref on managed zerocopy fragments would double-release pages owned by userspace/ubuf state, while failing to unref ordinary fragments leaks page/netmem references. Incorrect `recycle` propagation can either bypass page-pool reuse or return pages to the wrong lifetime domain.

## Test/Build Signals
Build with and without `CONFIG_PAGE_POOL` and zerocopy networking options. Runtime signals include balanced page/netmem refcounts, page-pool recycling counters, absence of double-free/refcount warnings, and successful skb free paths for ordinary, page-pool, and zerocopy-fragment skbs.
