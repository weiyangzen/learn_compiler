# Research: sources/linux/include/linux/if_bridge.h

## Purpose
This header exposes kernel bridge integration helpers, bridge port flags, multicast snooping queries, VLAN/MST state access, and FDB/offload hooks while importing bridge UAPI definitions.

## Important APIs/Data Structures
`struct br_ip` represents multicast or bridge address keys with IPv4/IPv6/source/destination fields plus protocol and VLAN ID. `struct br_ip_list` links those keys. The `BR_*` bit definitions describe bridge port modes such as hairpin, learning, flooding, proxy ARP, multicast-to-unicast, VLAN tunnel, locked ports, and neighbour suppression. Exported APIs cover `brioctl_set()`, `br_ioctl_call()`, multicast adjacency/querier/router checks, bridge VLAN/PVID/proto/MST queries, FDB lookup, offload clearing, STP state, and ageing time.

## Control Flow
Most functions are declarations or config-gated stubs. When bridge features are disabled, inline fallbacks return neutral values such as false, zero, `NULL`, or `-EINVAL`, allowing callers to compile without bridge support.

## Dependencies
It depends on netdevice types, bridge UAPI definitions, bit operations, and IPv6 address support when `CONFIG_IPV6` is enabled.

## Integration Points
Switchdev, multicast routing, VLAN-aware drivers, netlink/ioctl bridge configuration, STP users, and offload code use these hooks to query bridge state without depending on bridge internals.

## Risks
Callers must handle disabled-feature fallbacks. Multicast defaults differ by helper: lack of bridge snooping reports no querier but assumes adjacent router presence. VLAN/MST queries require correct locking context in their implementations.

## Test/Build Signals
Signals include bridge, VLAN filtering, IGMP snooping, switchdev offload, and allnoconfig builds that exercise the stubs.
