# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_protocol_type.h

## Purpose

`ice_protocol_type.h` defines protocol identifiers, tunnel categories, hardware protocol IDs, packet-header layouts, metadata layouts, and extraction structures used by the ice switch/filter/parser code. It is a shared contract for mapping packet protocols and metadata into field vectors and recipes.

## Important APIs/Data Structures

- Recipe limits include `ICE_NUM_WORDS_RECIPE`, `ICE_MAX_CHAIN_RECIPE`, `ICE_MAX_CHAIN_RECIPE_RES`, `ICE_MAX_CHAIN_WORDS`, and `ICE_CHAIN_FV_INDEX_START`.
- `enum ice_protocol_type` defines software protocol categories such as MAC, ethertype, VLAN, IPv4/IPv6, TCP/UDP, VXLAN, Geneve, NVGRE, GTP, PFCP, PPPoE, L2TPv3, SCTP, and metadata.
- `enum ice_sw_tunnel_type` classifies tunnel programming scope.
- `enum ice_prot_id` defines hardware parser protocol IDs and special metadata/invalid IDs.
- Header structs model Ethernet, ethertype, VLAN, IPv4, IPv6, SCTP, L4, UDP tunnel, GTP, PFCP, PPPoE, L2TPv3, NVGRE, and hardware metadata.
- `union ice_prot_hdr` provides a maximum-sized view for protocol extraction offsets.
- `struct ice_protocol_entry` maps software protocol types to hardware protocol IDs.
- `struct ice_prot_ext_tbl_entry` maps words within a protocol structure to byte offsets.
- `struct ice_prot_lkup_ext` stores field masks and field-vector words for recipe lookup.

## Control Flow

This header has no executable control flow. It defines constants and layouts consumed by code that builds switch recipes, filter lookups, protocol extraction tables, and metadata matches.

## Dependencies

- Uses kernel/network types and macros such as `ETH_ALEN`, `GENMASK`, `BIT`, `__be16`, `__be32`, `__be64`, `__packed`, and `__aligned`.
- Depends on `struct ice_fv_word` being defined before `struct ice_prot_lkup_ext` is used by consumers.
- Protocol IDs and offsets must stay consistent with hardware parser and package definitions.

## Integration Points

- Switch recipe and flow/filter programming code uses protocol IDs, tunnel types, and field-vector limits.
- Parser and profile code can use hardware protocol IDs and protocol header structures to map packet offsets to match fields.
- Metadata constants describe MDID fields used for source port, PTYPE, packet length, source VSI, VLAN/tunnel flags, TCP flags, and error flags.
- Tunnel-specific header layouts support VXLAN/Geneve-like VNI extraction, GTP, PFCP, PPPoE, L2TPv3, and NVGRE matching.

## Risks

- Header structure layout and endian annotations are part of the matching contract; incorrect packing/alignment can produce wrong field offsets.
- Several constants duplicate hardware protocol IDs; drift from hardware/package definitions can break flow classification.
- Metadata bit definitions depend on package support, and the source comments note not all MDIDs are usable by the switch block for all package versions.
- Recipe limits constrain chaining and extraction; exceeding them must be handled by callers.

## Test/Build Signals

- Build coverage should validate all protocol structs and enums remain visible to switch/parser consumers.
- Flow programming tests should cover representative protocols and tunnels, including metadata-based matches.
- Layout tests or static assertions are useful for header sizes and offsets used by extraction tables.
- Compatibility tests should run across package versions because metadata availability can vary.
