# Research: sources/linux/include/linux/if_macvlan.h

## Purpose
This header defines shared macvlan/macvtap kernel structures and helpers for virtual MAC-layer devices stacked on a lower netdevice.

## Important APIs/Data Structures
`struct macvlan_dev` stores the virtual device, list/hash nodes, port/lowerdev pointers, device reference tracking, acceleration private data, per-CPU VLAN-style stats, multicast filter bitmap, feature state, mode, flags, MAC address count, broadcast queue request, and optional netpoll. Helpers include `macvlan_count_rx()`, common setup/newlink/dellink/register declarations, lower-device lookup, acceleration private lookup, destination-filter capability checks, and L2 forwarding offload release.

## Control Flow
Receive accounting updates per-CPU counters under `u64_stats_sync` on success or increments errors on failure. Link creation/deletion and rtnl registration are delegated to exported functions. Config-gated lower-device lookup `BUG()`s if used without macvlan support.

## Dependencies
It depends on link/VLAN headers, list/netdevice/netlink support, rtnetlink helpers, and per-CPU u64 stats.

## Integration Points
Macvlan, macvtap, rtnetlink link creation, lower-device offload, multicast filtering, and netpoll paths use this contract.

## Risks
Stats updates must preserve per-CPU synchronization. Calling macvlan-specific helpers on non-macvlan devices or disabled configurations is unsafe. Offload release mutates `accel_priv` and unicast filters.

## Test/Build Signals
Signals include macvlan/macvtap builds, netlink create/delete tests, RX stats validation, multicast filtering behavior, and lower-device offload tests.
