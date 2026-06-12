# Research: sources/linux/net/core/skbuff.c

## Purpose

`skbuff.c` implements the core Linux networking packet-buffer lifecycle around `struct sk_buff`. It provides allocation and construction of skb heads, data-area growth and trimming, cloning and copying, fragment/page-pool ownership, zero-copy support, checksum/copy helpers, queue/list manipulation, segmentation for GSO/GRO, protocol header editing helpers, timestamp/error-queue delivery, skb extension storage, deferred freeing, and small initialization hooks.

This file is a central integration point between drivers, protocol stacks, BPF/XDP-facing paths, socket memory accounting, page-pool recycling, and netdevice feature handling. Most exported functions here are generic primitives used throughout the networking stack rather than protocol-specific logic.

## Important APIs and Data Structures

- `struct sk_buff` is the packet shell whose important fields here include `head`, `data`, `tail`, `end`, `len`, `data_len`, `truesize`, `users`, `sk`, `destructor`, header offsets, checksum state, GSO metadata, fragment metadata, `pfmemalloc`, `head_frag`, `pp_recycle`, and optional `extensions`.
- `struct skb_shared_info` lives at the end of the skb data area and carries `nr_frags`, `frags[]`, `frag_list`, `dataref`, `gso_size`, `gso_type`, `gso_segs`, zero-copy flags, and tx flags.
- Per-CPU allocation caches are represented by `struct napi_alloc_cache`, `napi_alloc_cache`, and `netdev_alloc_cache`; they optimize skb head and page-frag allocation in NAPI/softirq paths.
- Drop reason registration is exposed via `drop_reasons_by_subsys`, `drop_reasons_register_subsys()`, and `drop_reasons_unregister_subsys()`, tying core skb drops to `enum skb_drop_reason` tracing.
- Allocation/build APIs include `__alloc_skb()`, `__netdev_alloc_skb()`, `napi_alloc_skb()`, `build_skb()`, `napi_build_skb()`, `slab_build_skb()`, and `build_skb_around()`.
- Lifetime APIs include `__kfree_skb()`, `sk_skb_reason_drop()`, `kfree_skb_list_reason()`, `consume_skb()`, `napi_consume_skb()`, `kfree_skb_partial()`, and page-pool helpers such as `napi_pp_put_page()`.
- Copy/clone/headroom APIs include `skb_clone()`, `skb_copy()`, `__pskb_copy_fclone()`, `pskb_expand_head()`, `skb_realloc_headroom()`, `skb_expand_head()`, `skb_copy_expand()`, and `__skb_unclone_keeptruesize()`.
- Data movement APIs include `skb_put()`, `skb_push()`, `skb_pull()`, `skb_trim()`, `___pskb_trim()`, `__pskb_pull_tail()`, `skb_copy_bits()`, `skb_store_bits()`, `skb_splice_bits()`, `skb_send_sock()`, `skb_to_sgvec()`, and `skb_splice_from_iter()`.
- Checksum APIs include `skb_checksum()`, `skb_copy_and_csum_bits()`, `skb_crc32c()`, `__skb_checksum_complete_head()`, `__skb_checksum_complete()`, `skb_partial_csum_set()`, `skb_checksum_setup()`, and `skb_checksum_trimmed()`.
- Segmentation and coalescing APIs include `skb_try_coalesce()`, `skb_segment_list()`, `skb_segment()`, `skb_shift()`, `skb_split()`, and `skb_condense()`.
- Protocol header editing APIs include VLAN helpers (`skb_vlan_untag()`, `skb_vlan_pop()`, `skb_vlan_push()`), Ethernet helpers (`skb_eth_pop()`, `skb_eth_push()`), MPLS helpers (`skb_mpls_push()`, `skb_mpls_pop()`, `skb_mpls_update_lse()`, `skb_mpls_dec_ttl()`), and `__vlan_get_protocol_offset()`.
- Optional metadata storage is handled through `struct skb_ext` and APIs such as `__skb_ext_alloc()`, `__skb_ext_set()`, `skb_ext_add()`, `__skb_ext_del()`, and `__skb_ext_put()`.

## Control Flow

Allocation paths start in callers such as `__alloc_skb()`, `__netdev_alloc_skb()`, or `napi_alloc_skb()`. They select the normal, fclone, small-head, NAPI-cache, or page-frag path, reserve headroom as needed, allocate data via `kmalloc_reserve()` or page-frag helpers, initialize the skb and `skb_shared_info` through `__finalize_skb_around()`, and set RX/pfmemalloc/page-frag flags. `build_skb()` and `napi_build_skb()` instead wrap an externally supplied data buffer and mark the head as a fragment.

Freeing flows through reference checks and reason-aware tracing. `sk_skb_reason_drop()` and `consume_skb()` drop the skb reference; once the last reference is reached, `skb_release_all()` drops dst/destructor/netfilter/extensions state and calls `skb_release_data()` for page, frag-list, zero-copy, and head memory release. The shell is returned to slab, fclone cache, NAPI cache, or deferred free machinery depending on context and skb flags.

Clone and copy paths preserve or duplicate different layers of ownership. `skb_clone()` allocates a new skb shell and shares data by increasing `skb_shared_info` references. `skb_copy()` creates a fully linear private copy. `__pskb_copy_fclone()` copies the linear header but shares paged data. `pskb_expand_head()` reallocates the skb head, fixes all header offsets, handles cloned fragments and zero-copy refs, and may adjust `truesize` for socket accounting.

Linear and non-linear data access repeatedly follows the same traversal pattern: process the linear head first, then `nr_frags`, then recursive `frag_list` skbs. `skb_copy_bits()`, `skb_store_bits()`, `skb_checksum()`, and `skb_copy_and_csum_bits()` all enforce bounds and readability before walking fragments with page mappings.

Segmentation in `skb_segment()` inspects GSO metadata, device features, checksum capability, scatter-gather support, and frag-list shape. It then builds a linked list of output skbs, either copying payload into linear buffers or sharing fragments with reference increments, computes or defers checksums, updates GSO-partial metadata, and transfers socket write ownership to the final segment where needed. `skb_segment_list()` is the specialized frag-list path for GRO-produced skbs.

Protocol header editing helpers usually ensure writable headroom/data, manipulate headers with `skb_push()`, `skb_pull()`, `memmove()`, and metadata offset adjustments, then update protocol fields and checksum state. VLAN, Ethernet, and MPLS helpers are intended for forwarding, tunnel, and classifier/action paths.

## Dependencies

- Kernel memory APIs: slab caches, `kmalloc`, `krealloc`, bulk allocation/free, page refs, page fragments, and `struct page_pool`.
- Networking core headers: `net/sock.h`, `net/dst.h`, `net/checksum.h`, `net/gro.h`, `net/gso.h`, `net/page_pool/helpers.h`, `net/dropreason.h`, XDP socket destructors, MPTCP/MCTP/CAN/MPLS helpers, and local `dev.h`, `devmem.h`, `netmem_priv.h`, and `sock_destructor.h`.
- Concurrency and lifetime primitives: refcounts, atomics, local locks, RCU, bottom-half context assumptions, softirq/NAPI context, tracepoints, and static keys.
- Optional build-time features: `CONFIG_SKB_EXTENSIONS`, `CONFIG_PAGE_POOL`, `CONFIG_NET_CRC32C`, `CONFIG_NET_CLS_ACT`, tracepoints, KASAN mempool poisoning, and GSO/GRO feature flags.
- User/kernel data helpers: `iov_iter`, pipe/splice APIs, `copy_from_iter`, `copy_to_iter`, highmem mappings, and user namespace/capability headers.

## Integration Points

- Device drivers consume allocation helpers such as `netdev_alloc_skb()`, `napi_alloc_skb()`, `build_skb()`, page-frag allocation, checksum completion, and segmentation preparation.
- Protocol stacks depend on skb geometry operations, queue primitives, checksum setup, error queues, timestamp delivery, and `skb_send_sock()` for moving skb data into sockets.
- Socket memory accounting is integrated through `skb_set_owner_*`, destructors such as `sock_wfree`, `sk_wmem_alloc`, `sk_rmem_alloc`, `truesize`, and error queue accounting.
- BPF, tracing, and diagnostics integrate via drop reasons, skb tracepoints, `skb_dump()`, skb extensions, and fields that BPF programs and classifiers inspect or mutate.
- Page-pool and zero-copy users rely on `pp_recycle`, `skb_zcopy()`, ubuf callbacks, managed fragment references, and conversion between skb frags and page/netmem references.
- GSO/GRO integrates through `skb_shared_info` segmentation fields, `skb_segment()`, `skb_segment_list()`, `net_gso_ok()`, `NETIF_F_*` feature checks, and checksum offload decisions.

## Risks

- Refcount and ownership bugs can cause leaks, double frees, page-pool recycling races, stale zero-copy callbacks, or socket memory-accounting imbalance.
- Many helpers assume specific context: some require non-shared skbs, writable heads, softirq/NAPI context, socket locks, disabled bottom halves, or linear skbs. Violating these assumptions can panic, corrupt geometry, or create hard-to-debug races.
- `skb_put()` and `skb_push()` intentionally panic on overrun/underrun; callers must prove headroom/tailroom first.
- Non-linear traversal must handle unreadable netmem frags, nested frag lists, cloned fragments, and GSO frag-list constraints. Incorrect assumptions here can break checksum, segmentation, or BPF data access.
- `truesize` and pfmemalloc handling affect memory pressure behavior; under-accounting or inappropriate reserve use can destabilize sockets under load.
- Feature-conditional code means build coverage must include configurations with page pool, skb extensions, stream/CRC/checksum options, and without them.

## Test and Build Signals

- Compile coverage should include `net/core/skbuff.o` across configurations enabling and disabling `CONFIG_SKB_EXTENSIONS`, `CONFIG_PAGE_POOL`, `CONFIG_NET_CRC32C`, tracing, KASAN, and common offload features.
- Runtime signals include skb drop/consume tracepoints, `skb_dump()` output, WARN/BUG checks in geometry operations, page-pool recycling counters, socket memory pressure behavior, and netdevice checksum fault reports.
- Functional validation should exercise RX allocation through NAPI and non-NAPI drivers, TX completion/freeing, fragmented and frag-list packets, GSO/GRO segmentation, VLAN/MPLS header edits, zerocopy sends, splice/sendmsg paths, and error/timestamp queues.
- Focused regression tests should check cloned skb expansion, `skb_copy_bits()` across linear/frags/frag_list boundaries, checksum recomputation after trim/pull, `skb_try_coalesce()` accounting, and `skb_segment()` behavior under different `NETIF_F_SG`, checksum, and GSO-partial feature combinations.
