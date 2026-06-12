# Research: sources/linux/net/core/gro.c

## Purpose
`gro.c` implements core Generic Receive Offload mechanics. It registers protocol offload handlers, merges compatible packets into larger skbs, flushes completed GRO packets, supports NAPI skb and fragment-based GRO entry points, and maintains per-GRO-node packet lists and hash buckets.

## Important APIs/Data Structures
Exported APIs include `dev_add_offload()`, `dev_remove_offload()`, `skb_gro_receive()`, `__gro_flush()`, `gro_find_receive_by_type()`, `gro_find_complete_by_type()`, `gro_receive_skb()`, `napi_get_frags()`, `napi_gro_frags()`, and `__skb_gro_checksum_complete()`. Local lifecycle helpers `gro_init()` and `gro_cleanup()` initialize and tear down `struct gro_node`.

The important structures are `struct packet_offload`, `struct gro_node`, `struct gro_list`, `struct napi_gro_cb`, `struct sk_buff`, and `struct skb_shared_info`. `net_hotdata.offload_base` stores protocol offload handlers, protected by `offload_lock` for updates and RCU for readers.

## Control Flow
Offload registration inserts handlers into `net_hotdata.offload_base` ordered by priority; removal deletes under the spinlock and waits for `synchronize_net()`. Receive flow starts in `gro_receive_skb()` or `napi_gro_frags()`, marks the skb with NAPI/GRO identity, resets GRO offsets, and calls `dev_gro_receive()`.

`dev_gro_receive()` selects a hash bucket, compares the incoming skb with held candidates through `gro_list_prepare()`, finds a protocol handler by Ethernet type, initializes the GRO control block, sets checksum state, and invokes the handler's `gro_receive()` callback. Depending on callback results, it consumes, merges, completes an old skb, passes the skb normally, or holds it in the GRO hash list. The per-bucket list is capped by `MAX_GRO_SKBS`; when full, the oldest entry is completed.

`skb_gro_receive()` handles the actual skb merge. It avoids mixing page-pool and non-page-pool packets, rejects zerocopy skbs, enforces GRO size limits, tries to merge fragments directly where possible, falls back to frag_list chaining, transfers ownership, updates lengths/truesize, and records merged state. Flush paths complete packets by invoking protocol `gro_complete()` callbacks and then passing normal packets up with `gro_normal_one()`.

## Dependencies
This file depends on GRO protocol callbacks, skb fragment APIs, NAPI, net hotdata tunables, busy polling state, tracing, checksum helpers, VLAN/meta/conntrack skb metadata, PSP coalescing helpers, and RCU. It relies on protocol-specific callbacks such as IPv4/IPv6 GRO receive and complete through indirect calls.

## Integration Points
Network drivers and NAPI paths feed skbs or page fragments into this file. Protocol modules register `packet_offload` callbacks here. GSO later consumes GRO-created metadata such as `gso_size` and segment counts. `gro_cells.c` uses NAPI GRO receive from per-CPU cells, and `gso.c` uses the same offload handler registry for segmentation.

## Risks
GRO is a hot path where small regressions are costly. Incorrect metadata comparison can merge packets that should stay separate. Fragment ownership is subtle, especially page-pool recycling, stolen heads, shared frags, pfmemalloc, and skb destructor transfer. Size checks must preserve legacy and modern GRO limits. Failure to flush held packets during cleanup or NAPI completion risks leaks or reordering. Protocol callbacks must set `same_flow`, `flush`, and header offsets consistently.

## Test/Build Signals
Compile-time checks validate `napi_gro_cb` placement and size assumptions. Tracepoints around GRO receive/frags provide runtime observation. Validation should include TCP and non-TCP GRO, encapsulated packets, GSO skbs entering GRO, fragment-only receive, checksum-complete and checksum-unnecessary paths, max bucket pressure, flush-old behavior, handler registration/removal under RCU, and cleanup freeing all held skbs.
