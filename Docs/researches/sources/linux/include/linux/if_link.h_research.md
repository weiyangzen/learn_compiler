# Research: sources/linux/include/linux/if_link.h

## Purpose
This header imports link UAPI definitions and adds kernel-only VF information structures that should not be exposed directly to user space.

## Important APIs/Data Structures
`struct ifla_vf_stats` contains 64-bit RX/TX packet, byte, broadcast, multicast, and dropped counters. `struct ifla_vf_info` carries VF index, MAC bytes, VLAN, QoS, spoof-check, link state, min/max TX rates, RSS query enablement, trust flag, and VLAN protocol.

## Control Flow
There are no helpers or runtime flow. Producers populate the structures while collecting SR-IOV VF state; consumers read fields for netlink or internal reporting assembly.

## Dependencies
It includes `uapi/linux/if_link.h` for the public link constants and related definitions.

## Integration Points
SR-IOV netdevice drivers, rtnetlink handlers, and link configuration code use these structures as internal aggregation records for VF state and statistics.

## Risks
The comment explicitly notes these are not for direct user-space exposure. Size and field semantics must stay aligned with rtnetlink translation code. The fixed 32-byte MAC field can hide assumptions about address family length.

## Test/Build Signals
Build signals come from rtnetlink and SR-IOV drivers. Runtime signals include `ip link` VF reporting, VLAN protocol display, rate-limit configuration, and driver stats consistency.
