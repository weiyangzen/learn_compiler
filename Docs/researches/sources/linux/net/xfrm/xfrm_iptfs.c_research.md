# Research: sources/linux/net/xfrm/xfrm_iptfs.c

## Purpose
`xfrm_iptfs.c` implements XFRM tunnel mode callbacks for IP-TFS/AGGFRAG (RFC 9347). It aggregates multiple inner IP packets into ESP AGGFRAG payloads, fragments oversized inner packets across multiple tunnel packets, reorders inbound tunnel packets, and reassembles fragmented inner packets.

## Important APIs/data structures
- `struct xfrm_iptfs_config` stores packet size, queue size, reorder window, and don't-fragment configuration.
- `struct xfrm_iptfs_data` stores per-SA queues, timers, payload MTU, reorder window state, and reassembly state.
- `iptfs_input()` handles inbound AGGFRAG payloads and returns `-EINPROGRESS` after consuming the skb.
- `iptfs_output_collect()` replaces normal output to queue inner packets for aggregation/fragmentation.
- `iptfs_prepare_output()` builds outer IPv4/IPv6 AGGFRAG headers.
- `iptfs_user_init()`, `iptfs_copy_to_user()`, and `iptfs_sa_len()` handle netlink SA attributes.
- `iptfs_mode_cbs` registers all mode callbacks for `XFRM_MODE_IPTFS`.

## Control flow
Outbound packets enter `iptfs_output_collect()`, optionally segment GSO, enforce don't-fragment PMTU, enqueue under the XFRM state lock, and start a high-resolution delay timer. `iptfs_delay_timer()` drains the queue, `iptfs_output_queued()` converts the first packet into an AGGFRAG skb, fragments it if needed, appends additional queued packets when space remains, and calls `xfrm_output()`. Inbound packets enter `iptfs_input()`, optionally pass through a reorder window keyed by ESP sequence, then `iptfs_input_ordered()` parses the AGGFRAG header, continues any fragment reassembly, extracts complete inner IPv4/IPv6 packets, and reinjects them through `xfrm_input(..., -2)`.

## Dependencies
The file depends on XFRM mode callbacks, ESP sequence numbers in `XFRM_SKB_CB`, AEAD block/auth sizes for MTU calculation, skb sequence readers and fragment manipulation, hrtimers, ICMP/ICMPv6 PMTU reporting, ECN helpers, `xfrm_inout.h`, and `trace_iptfs.h`.

## Integration points
`xfrm_register_mode_cbs(XFRM_MODE_IPTFS, ...)` exposes the mode to XFRM state creation. `xfrm_output.c` and `xfrm_device.c` recognize `XFRM_MODE_IPTFS` for offload metadata and pointer preparation. The compat layer copies IP-TFS netlink attributes for 32-bit userspace.

## Risks
Queue accounting, timer concurrency, skb fragment sharing, and reorder/reassembly windows are high-risk areas. Dropped or delayed ESP sequences can abort in-progress reassembly. PMTU can change between enqueue and dequeue. The code intentionally clears outer DSCP/ECN for AGGFRAG, so policy expectations around traffic class must match RFC behavior.

## Test/build signals
Build with `CONFIG_XFRM_IPTFS`. Runtime signals include SA creation with `XFRMA_IPTFS_*` attributes, aggregation of small packets, fragmentation/reassembly of large inner packets, reorder-window recovery and drop timer behavior, don't-fragment PMTU errors, visible `iptfs` tracepoints, and clean module unload after queued or reordered skbs are freed.
