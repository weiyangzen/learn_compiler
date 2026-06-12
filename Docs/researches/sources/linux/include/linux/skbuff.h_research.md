# Research: sources/linux/include/linux/skbuff.h

## Purpose
This header defines the Linux networking socket buffer interface: packet metadata, packet storage geometry, fragment descriptors, shared tail metadata, queue primitives, copy-on-write helpers, checksum/timestamp helpers, zerocopy state, receive/transmit allocation wrappers, and protocol header accessors. It is the central contract used by network protocols, drivers, traffic control, BPF hooks, netfilter, and socket datagram paths to pass packets through the kernel.

## Important APIs/Data Structures
Core data structures are `struct sk_buff`, `struct skb_shared_info`, `skb_frag_t`, `struct sk_buff_head`, `struct ubuf_info`, `struct ubuf_info_msgzc`, `struct skb_shared_hwtstamps`, `struct skb_seq_state`, and optional extension containers such as `struct nf_bridge_info`, `struct tc_skb_ext`, and `struct skb_ext`. Important constants include checksum states (`CHECKSUM_NONE`, `CHECKSUM_UNNECESSARY`, `CHECKSUM_COMPLETE`, `CHECKSUM_PARTIAL`), GSO flags (`SKB_GSO_*`), zerocopy flags (`SKBFL_*`), allocation flags (`SKB_ALLOC_*`), geometry macros (`SKB_DATA_ALIGN`, `SKB_WITH_OVERHEAD`, `SKB_TRUESIZE`, `NET_IP_ALIGN`, `NET_SKB_PAD`), and reference/dataref masks.

The exported API surface is broad: allocation/build helpers (`__alloc_skb()`, `alloc_skb()`, `build_skb()`, `napi_alloc_skb()`, `netdev_alloc_skb()`), lifetime helpers (`kfree_skb_reason()`, `consume_skb()`, `skb_unref()`, `skb_get()`), queue operations (`skb_queue_head_init()`, `skb_queue_tail()`, `skb_dequeue()`, splice/purge/walk helpers), data movement (`skb_put()`, `skb_push()`, `skb_pull()`, `pskb_may_pull()`, `skb_trim()`, `skb_copy_bits()`, `skb_store_bits()`), cloning/COW (`skb_clone()`, `skb_copy()`, `skb_unclone()`, `skb_cow()`, `skb_linearize()`), fragment management (`skb_fill_page_desc()`, `skb_add_rx_frag()`, `skb_frag_dma_map()`), flow dissection/hash helpers, VLAN/MPLS/ethernet manipulation, timestamp APIs, and checksum validation/update helpers.

## Control Flow
SKB users normally allocate or build a buffer, reserve headroom, append or attach data, set protocol/header offsets, queue it on an `sk_buff_head` or hand it to a protocol/driver, then release it through `consume_skb()` or `kfree_skb_reason()`. Linear data lives between `data` and `tail`; paged payload lives in `skb_shared_info.frags` and `frag_list`; helpers keep `len`, `data_len`, `truesize`, and `nr_frags` synchronized. Cloning shares packet data through `skb_shared_info.dataref`, while headerless/payload-only clones split writable-header accounting from payload references.

Receive paths use `pskb_may_pull*()` and header-pointer helpers to ensure data is accessible before parsing, then call checksum/timestamp helpers as headers are pushed, pulled, or trimmed. Transmit paths consult checksum/GSO/zerocopy metadata, possibly segment with `skb_segment()`, map fragments for DMA, and complete zerocopy via `ubuf_info` callbacks. Queue helpers have lockless internal variants (`__skb_*`) for callers that already hold the right lock and locked external variants implemented elsewhere.

## Dependencies
The header depends on a large kernel networking and memory vocabulary: `struct sock`, `struct net_device`, `struct dst_entry`, pages/netmem/page_pool, DMA mapping, `iov_iter`, scatterlists, BPF flow dissectors, cpumasks/cache alignment, refcounts, atomics, RCU, netfilter, traffic control, socket timestamp UAPI types, and many `CONFIG_*` feature switches. It also assumes architecture-specific endian bitfield layout and optional offset-vs-pointer storage for `sk_buff_data_t`.

## Integration Points
Every major networking layer integrates here: NIC drivers allocate RX skbs and consume TX skbs, protocols parse and modify headers with the offset helpers, sockets use datagram receive/copy/free helpers, netfilter and traffic control read/write skb metadata, BPF/sk_msg stores redirect state in `_sk_redir`, page pool and NAPI use recycling helpers, and hardware offload paths consume checksum/GSO/timestamp fields. The `skb_shared_info` tail layout is also an ABI-like internal contract for allocator and clone code.

## Risks
The largest risks are metadata/data length divergence, out-of-bounds header offsets, misuse of `__skb_*` lockless queue helpers, incorrect reference handling for cloned or zerocopy buffers, stale no-ref dst entries outside RCU read-side protection, checksum state corruption after data movement, and fragment lifetime bugs across page_pool/netmem/ubuf ownership. Bitfield layout constants must stay synchronized with `struct sk_buff`, and changes to shared-tail layout can break allocator, clone, GSO, and driver assumptions.

## Test/Build Signals
Build signals include allmodconfig-style coverage across `CONFIG_SMP`, `CONFIG_SKB_EXTENSIONS`, BPF, netfilter, traffic control, page_pool, highmem, debug net, and zerocopy options. Runtime signals include packet forwarding/receive/transmit success, KASAN/KMSAN/UBSAN cleanliness on skb parsing, `CONFIG_DEBUG_NET` warnings, refcount diagnostics, checksum offload correctness, GSO segmentation tests, NAPI/page_pool recycling tests, and socket datagram/BPF selftests.
