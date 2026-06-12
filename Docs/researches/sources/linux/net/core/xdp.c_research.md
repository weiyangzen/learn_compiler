# Research: sources/linux/net/core/xdp.c

## Purpose
`xdp.c` implements core XDP runtime support: RX queue registration, XDP memory model registration, return/free paths for XDP buffers and frames, conversion from XDP buffers/frames to sk_buffs, AF_XDP zero-copy conversion helpers, metadata kfunc registration, and net_device XDP feature flag updates.

## Important APIs/Data Structures
Global memory-provider state uses `mem_id_pool`, `mem_id_lock`, `mem_id_ht`, and `struct xdp_mem_allocator` records keyed by `struct xdp_mem_info.id`. RX queue lifecycle is represented by `struct xdp_rxq_info` and the local registration states `REG_STATE_NEW`, `REG_STATE_REGISTERED`, `REG_STATE_UNREGISTERED`, and `REG_STATE_UNUSED`.

Exported registration APIs include `__xdp_rxq_info_reg()`, `xdp_rxq_info_unreg()`, `xdp_rxq_info_reg_mem_model()`, `xdp_reg_mem_model()`, `xdp_reg_page_pool()`, `xdp_unreg_page_pool()`, and `xdp_rxq_info_attach_page_pool()`. Return APIs include `__xdp_return()`, `xdp_return_frame()`, `xdp_return_frame_rx_napi()`, `xdp_return_frame_bulk()`, `xdp_return_frag()`, and `xdp_return_buff()`.

Packet conversion APIs include `xdp_convert_zc_to_xdp_frame()`, `xdp_build_skb_from_buff()`, `xdp_build_skb_from_zc()`, `__xdp_build_skb_from_frame()`, `xdp_build_skb_from_frame()`, and `xdpf_clone()`. Metadata and feature APIs include the `bpf_xdp_metadata_*` kfunc stubs, `bpf_xdp_metadata_kfunc_id()`, `bpf_dev_bound_kfunc_id()`, `xdp_set_features_flag*()`, and redirect-target feature helpers.

## Control Flow
RX queue registration validates the device and current state, resets the `xdp_rxq_info`, stores device/queue/fragment information, and marks the queue registered. Memory registration validates the memory type, lazily initializes the rhashtable, allocates a cyclic ID through the IDA, inserts the allocator record, and for page-pool memory connects page-pool teardown to `mem_allocator_disconnect()`.

Unregistration clears the caller's memory info first, then uses the saved memory type and ID to destroy page pools or let allocator disconnect callbacks remove rhashtable entries. RCU-delayed free returns allocator IDs to the IDA only after readers can no longer find the allocator record.

XDP return paths choose the release operation from `enum xdp_mem_type`: page-pool returns through page-pool APIs, shared page fragments through `page_frag_free()`, order-0 pages through `put_page()`, and XSK buffers through `xsk_buff_free()`. Frame and buffer wrappers walk fragment lists before returning the head buffer, with bulk return batching page-pool frame memory under RCU.

skb conversion builds skb heads around XDP-owned data or copies zero-copy AF_XDP data into new page-pool-backed buffers, preserves metadata length where possible, records RX queue information, imports frags, marks recyclable page-pool skbs, computes protocol with `eth_type_trans()`, and scrubs `xdp_frame` storage when it is reused as skb backing memory.

## Dependencies
The file depends on BPF/BTF kfunc registration, page-pool helpers, AF_XDP driver hooks, rhashtable and IDA allocation, RCU, NAPI skb construction, skb fragment helpers, netdevice locking and notifier APIs, `trace/events/xdp.h`, and XDP private memory allocator definitions.

## Integration Points
NIC drivers call RXQ and memory-model registration during queue setup and use return/build helpers after XDP actions. AF_XDP integrates through `MEM_TYPE_XSK_BUFF_POOL`, `xsk_pool_set_rxq_info()`, and zero-copy conversion/free paths. BPF integrates through XDP metadata kfunc IDs registered for `BPF_PROG_TYPE_XDP`. Network device feature changes are surfaced with `NETDEV_XDP_FEAT_CHANGE` notifiers.

## Risks
Memory ID lifecycle is sensitive: stale IDs, missing unregister calls, or page-pool disconnect races can lead to wrong allocator lookup or delayed memory leaks. Return paths assume the `mem_type` matches the actual backing allocator; mismatches reach warning paths or free memory with the wrong primitive. skb conversion must preserve headroom, metadata, fragment accounting, and recyclable page-pool ownership exactly. Feature updates require netdev locking or invisible-device context, and metadata kfunc IDs must stay aligned with BTF registration.

## Test/Build Signals
Build requires core networking and XDP support, with some behavior conditional on page-pool and AF_XDP support. Useful validation comes from kernel XDP selftests, AF_XDP zero-copy tests, page-pool recycling tests, skb conversion paths, driver unload/reload tests, BPF metadata kfunc tests, and lockdep/KASAN/KCSAN runs around queue teardown and page-pool disconnect.
