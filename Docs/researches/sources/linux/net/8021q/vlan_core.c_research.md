# Research: sources/linux/net/8021q/vlan_core.c

## Purpose
This file implements VLAN receive demultiplexing, VID filter bookkeeping, exported VLAN lookup helpers, and VLAN GRO offload registration.

## Important APIs/data structures
- `vlan_do_receive()` maps an skb with a hardware VLAN tag to its VLAN netdevice.
- `__vlan_find_dev_deep_rcu()` searches a device and master upper devices for a VLAN.
- `vlan_vid_add()` and `vlan_vid_del()` manage per-real-device VID references and hardware filters.
- `vlan_vid_info` tracks protocol, VID, and refcount in `vlan_info->vid_list`.
- `vlan_filter_push_vids()` and `vlan_filter_drop_vids()` replay filter state.
- `vlan_packet_offloads[]` registers GRO callbacks for 802.1Q and 802.1ad.

## Control flow
Receive handling finds the VLAN device from `skb->dev`, protocol, and VID, ensures a writable skb, drops if the VLAN device is down, retargets `skb->dev`, optionally reinserts the tag for non-reorder mode, applies ingress priority, clears hardware tag metadata, and updates per-CPU RX stats. VID add lazily allocates `vlan_info`, creates a `vlan_vid_info` if needed, programs hardware filters when capable, bumps refcount, and publishes `vlan_info` through RCU. VID delete decrements refcount, removes hardware filters at zero, and frees `vlan_info` by `call_rcu()` when empty. GRO parsing pulls VLAN headers and delegates to the encapsulated protocol's GRO callbacks.

## Dependencies
The file depends on skb VLAN helpers, netdevice VLAN feature flags, RTNL and RCU rules, per-CPU stats, hardware `ndo_vlan_rx_add_vid`/`ndo_vlan_rx_kill_vid`, and GRO APIs.

## Integration points
Lower receive paths call `vlan_do_receive()`. Drivers and stacked devices use exported VID helper functions. `vlan.c` uses filter replay and `vlan_uses_dev()`. GRO registration happens at `fs_initcall`.

## Risks
RCU lifetime and hardware filter refcounts must stay correct across nested users. Receive reinsertion of VLAN tags mutates skb data/headroom and can fail. GRO must compare VLAN headers to avoid coalescing different VLAN flows. Hardware filter operations can fail and require unwind.

## Test/build signals
Runtime tests should cover receive demux, VLAN device down drops, reorder vs non-reorder header behavior, VID add/delete refcounts, hardware filter error unwind, stacked master lookup, and GRO for C-tag/S-tag traffic.
