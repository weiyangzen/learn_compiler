# Research: sources/linux/include/linux/if_vlan.h

## Purpose
This header defines the kernel 802.1Q/802.1ad VLAN contract: wire header layouts, tag masks, per-device private state, RX/TX tag helpers, protocol extraction, software tag insertion/removal, hardware-accelerated tag storage, and feature filtering.

## Important APIs/Data Structures
`struct vlan_hdr` and `struct vlan_ethhdr` model VLAN wire headers. `vlan_pcpu_stats`, `vlan_priority_tci_mapping`, and `vlan_dev_priv` hold per-VLAN stats, QoS mappings, protocol/VID, lower device, proc state, and optional netpoll. Helpers expose tag presence/ID/CFI/priority, device identity and lower-device lookup, egress QoS lookup, VLAN vid add/delete, VLAN EtherType checks, hardware offload capability, tag insertion/removal, protocol discovery, skb protocol handling, multi-tag detection, feature masking, and header comparison.

## Control Flow
TX/RX paths either store tags in SKB accelerated fields or push/pull VLAN headers in packet data. Config-gated functions become neutral stubs without VLAN support. Protocol extraction walks nested VLAN tags through `__vlan_get_protocol_offset()` and may pull required header bytes.

## Dependencies
It depends on netdevice, etherdevice, rtnetlink, bug checks, VLAN UAPI, SKB helpers, RCU, netdevice notifiers, and feature flags.

## Integration Points
VLAN devices, bridges, macvlan, drivers with hardware VLAN offload, packet classifiers, and tunnel/stacking code use this header heavily.

## Risks
SKB headroom, mac-header offsets, endian conversion, and nested tag depth are critical. Disabled stubs can hide missing functionality if callers ignore return values. Multi-tag packets require conservative feature masking to avoid invalid checksum offload.

## Test/Build Signals
Signals include VLAN enabled/disabled builds, 802.1Q/802.1ad traffic tests, hardware offload tests, nested VLAN parsing, SKB headroom failure paths, and feature negotiation validation.
