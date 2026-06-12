# Research: sources/linux/include/net/xdp.h

## Purpose
This header defines the core XDP buffer/frame model, memory-provider registration, buffer-to-skb conversion APIs, return paths, RX queue metadata, attachment tracking, metadata kfunc IDs, feature flags, and driver metadata operations.

## Important APIs/Data Structures
- `enum xdp_mem_type`, `struct xdp_mem_info`, `struct xdp_rxq_info`, and `struct xdp_txq_info` identify memory providers and queues.
- `struct xdp_buff` represents packet data in driver RX context with data, metadata, hard-start, hard-end, flags, RX/TX queue info, and optional fragments.
- `struct xdp_frame` is the portable redirected/transmitted frame representation.
- Helpers convert between buff/frame/skb, add fragments, return memory, register RX queues/memory models/page pools, and update attachment info.
- `struct xdp_metadata_ops` and related enums expose device-bound metadata kfunc support such as RX timestamp, RSS hash, and VLAN tag.

## Control Flow
Drivers fill `xdp_buff` around received packet memory and run XDP programs. Depending on program action, packets are passed, dropped, redirected as `xdp_frame`, transmitted, or converted to skbs. Memory return functions release frames back to page pools, page fragments, or zero-copy providers. RX queue registration associates device/queue IDs and memory model with XDP execution and metadata.

## Dependencies
The header depends on skbuff, page pool, netmem/page APIs, BPF, netdevice features, DMA-safe memory models, fragments/shared-info layout, and optional `CONFIG_NET` metadata kfunc support.

## Integration Points
It is central to driver RX paths, devmap/cpumap/xskmap redirect, AF_XDP, page_pool, BPF verifier/runtime metadata kfuncs, and netdevice XDP feature advertisement.

## Risks
Pointer ordering and bounds are security-critical: data, metadata, hard-start, hard-end, and shared-info must remain consistent. Fragment support changes frame size and return behavior. Memory type registration and RX queue lifetime must pair unregister calls correctly. Feature flags must be updated under the right locks to avoid stale device capabilities.

## Test/Build Signals
Build should cover XDP with and without metadata kfunc support and AF_XDP. Runtime tests should cover buff-to-frame conversion, fragmented XDP, skb conversion, bulk returns, RX queue registration/unregistration, page_pool attachment, metadata kfuncs, redirect feature flags, and invalid metadata length rejection.
