# Research: sources/linux/include/uapi/linux/batadv_packet.h

## Purpose
`batadv_packet.h` defines the public on-wire packet ABI for the B.A.T.M.A.N. advanced mesh protocol. It assigns packet type values, protocol flags, TVLV container types, and packed packet header layouts used by batman-adv itself and user-space tools such as `batctl`.

## Important APIs/data structures
- Packet classification:
  - `enum batadv_packettype` separates local/special packet types from unicast packet types and reserves the high range.
  - `BATADV_UNICAST_MIN` and `BATADV_UNICAST_MAX` describe the unicast type range.
  - `enum batadv_subtype` identifies unicast-4addr payload subtypes such as plain data and DAT messages.
  - `BATADV_COMPAT_VERSION` declares the compatibility version used by tools.
- Feature and protocol flags:
  - `enum batadv_iv_flags` covers OGM forwarding/direct-link state.
  - `enum batadv_mcast_flags` advertises multicast behavior.
  - `enum batadv_tt_data_flags` controls translation-table TVLV contents.
  - `enum batadv_vlan_flags` reserves the top VLAN-ID bit for tag presence.
  - `enum batadv_bla_claimframe` identifies bridge-loop-avoidance claim frame types.
- Packet headers:
  - Routing and neighbor discovery: `batadv_ogm_packet`, `batadv_ogm2_packet`, and `batadv_elp_packet`.
  - ICMP and throughput meter: `batadv_icmp_header`, `batadv_icmp_packet`, `batadv_icmp_tp_packet`, and `batadv_icmp_packet_rr`.
  - Payload forwarding: `batadv_unicast_packet`, `batadv_unicast_4addr_packet`, `batadv_frag_packet`, `batadv_bcast_packet`, `batadv_mcast_packet`, `batadv_coded_packet`, and `batadv_unicast_tvlv_packet`.
  - TVLV payloads: `batadv_tvlv_hdr`, `batadv_tvlv_gateway_data`, `batadv_tvlv_tt_vlan_data`, `batadv_tvlv_tt_data`, `batadv_tvlv_tt_change`, `batadv_tvlv_roam_adv`, `batadv_tvlv_mcast_data`, and `batadv_tvlv_mcast_tracker`.
- Helper macros:
  - `batadv_tp_is_error(n)` treats throughput-meter return codes greater than 127 as errors.
  - `BATADV_*_HLEN` macros expose key header sizes.
  - `BATADV_RR_LEN` and `BATADV_ICMP_MAX_PACKET_SIZE` size route-record packets.

## Control flow
The header is declarative, but its layouts encode the mesh packet pipeline:
- Receivers inspect `packet_type` and dispatch to OGM, ELP, broadcast, multicast, unicast, ICMP, coded-packet, or TVLV handlers.
- Routing control packets carry `ttl`, sequence numbers, originator MAC addresses, and optional TVLV lengths that determine how much trailing data to parse.
- Unicast packets carry destination originator state and translation-table versioning; unicast-4addr adds source and subtype fields for DAT and special payloads.
- Fragment packets use endian-dependent bitfields to decode fragment number, priority, and reserved state.
- TVLV containers use a generic header followed by type-specific data and optional counted arrays, such as `batadv_tvlv_tt_data.vlan_data[]`.

## Dependencies
- Includes `asm/byteorder.h` for bitfield-endianness selection.
- Includes `linux/if_ether.h` for `ETH_ALEN`.
- Includes `linux/stddef.h` for flexible-array/counting annotations.
- Includes `linux/types.h` for `__u8`, `__be16`, `__be32`, and related UAPI integer types.
- Uses `#pragma pack(2)` to enforce packet-header alignment constraints.

## Integration points
- Shared between kernel batman-adv packet parsing/generation and user-space protocol tools.
- Aligns with `batman_adv.h`: TT client flags used in TVLV changes are defined in the netlink header, while packet-level TT data lives here.
- Integrates with Ethernet framing through fixed 6-byte MAC address fields and explicit comments about payload alignment after Ethernet headers.
- ICMP packet types and throughput-meter subtypes integrate with batman-adv ping, traceroute, and throughput measurement tools.
- TVLV definitions are extension points for gateway, DAT, network coding, translation table, roaming, and multicast features.

## Risks
- This is wire ABI. Changing enum values, field order, packing, or header sizes can break interoperability with other mesh nodes and tools.
- `#pragma pack(2)` is intentional; removing or altering it can introduce padding, misalign payloads, or leak uninitialized padding bytes.
- `batadv_frag_packet` bitfield order depends on `__BIG_ENDIAN_BITFIELD` or `__LITTLE_ENDIAN_BITFIELD`; builds without a defined byte-order mode intentionally fail.
- Multi-byte fields are mostly big-endian network-order fields, but `batadv_icmp_tp_packet.timestamp` is host-owned and documented as not requiring network order. Treating every field uniformly would be wrong.
- Flexible arrays and counted annotations require callers to validate trailing buffer lengths before dereferencing.

## Test/build signals
- Compile tests should include this header on both big-endian and little-endian configurations to exercise the fragment bitfield branch.
- ABI checks should verify `BATADV_OGM_HLEN`, `BATADV_OGM2_HLEN`, `BATADV_ELP_HLEN`, and `BATADV_ICMP_MAX_PACKET_SIZE`.
- Packet parser tests should cover each `batadv_packettype`, especially the unicast range and reserved range handling.
- Fuzz or bounds tests should validate TVLV length parsing and route-record array limits.
- Interoperability tests should verify that generated packet headers remain two-byte packed and preserve the documented Ethernet payload alignment.
