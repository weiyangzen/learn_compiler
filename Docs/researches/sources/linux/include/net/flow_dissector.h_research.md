# Research: sources/linux/include/net/flow_dissector.h

## Purpose
Defines the packet flow dissection contract: key structures, key identifiers, dissector layouts, hashing helpers, and optional BPF flow dissector attachment checks. It is the central shared description of fields extractable from packets.

## Important APIs/Data Structures
Key structs include `flow_dissector_key_control`, `basic`, VLAN/CVLAN, MPLS, tunnel options, IPv4/IPv6 addresses, ARP, ports/ranges, ICMP, Ethernet addresses, TCP flags, IP TOS/TTL, metadata, conntrack, PPPoE, L2TPv3, CFM, and IPsec SPI. `enum flow_dissector_key_id` indexes every supported key. `struct flow_dissector` records used keys and offsets into a caller-provided target container. `struct flow_keys` is the compact common key set used for hashing, with digest and hash helpers.

## Control Flow
Dissection users create or use a `struct flow_dissector`, check a key with `dissector_uses_key()`, and compute the target address with `skb_flow_dissector_target()`. Hash users fill `struct flow_keys`, then call `flow_hash_from_keys()` or the seed variant. The header also provides small initialization and MPLS-used-bit helpers.

## Dependencies
Uses Linux integer types, IPv6 addresses, siphash alignment, string operations, Ethernet UAPI constants, and tc flower key flag UAPI constants. It forward-declares BPF, network namespace, and skb types.

## Integration Points
Integrates with tc flower, flow offload, skb hashing, packet steering, BPF flow dissectors, tunnel option parsing, conntrack-aware classification, and software/hardware rule matching. Control flags are intentionally synchronized with `TCA_FLOWER_KEY_FLAGS_*`.

## Risks
Key ID, offset, and target container layout must agree exactly; a wrong offset corrupts match data. `used_keys` is a 64-bit bitmap, so adding keys must respect bitmap width assumptions. Tunnel option length is capped at `FLOW_DIS_TUN_OPTS_MAX`, and unsupported control flags may leak to user-visible errors.

## Test/Build Signals
Compile signals include tc flower, BPF flow dissector, and skb hash users. Behavioral signals are packet classification tests across IPv4, IPv6, VLAN stacking, MPLS, tunnels, conntrack, fragmented packets, and custom BPF dissector attachment.
