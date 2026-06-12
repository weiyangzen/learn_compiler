# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_flow.h

## Purpose

`ice_flow.h` defines the flow-profile vocabulary used by `ice_flow.c` and its callers. It provides hash field masks, protocol segment header flags, matchable field indices, RSS configuration types, flow profile/entry structures, raw parser RSS structures, and the public flow/RSS API declarations.

## Important APIs and Data Structures

Hash macros such as `ICE_FLOW_HASH_IPV4`, `ICE_FLOW_HASH_IPV6`, `ICE_FLOW_HASH_TCP_PORT`, `ICE_HASH_TCP_IPV4`, `ICE_FLOW_HASH_GTP_U_IPV4_EH`, `ICE_FLOW_HASH_PFCP_IPV6_SEID`, and related values encode common RSS input sets as `u64` bitmaps over `enum ice_flow_field`.

`enum ice_flow_seg_hdr` defines protocol header presence bits for L2, VLAN, IPv4/IPv6, ARP, ICMP, TCP, UDP, SCTP, GRE, GTP-C, GTP-U variants, PPPoE, PFCP, L2TP, ESP, AH, NAT-T ESP, and special IPv4/IPv6 fragment/other markers.

`enum ice_flow_field` enumerates match/hash fields. It intentionally fits in 64 bits, enforced by a `static_assert`, so hash and match sets can be stored in a `u64`.

Core structures include `struct ice_flow_seg_xtrct`, `struct ice_flow_fld_info`, `struct ice_flow_seg_fld_raw`, `struct ice_flow_seg_info`, `struct ice_flow_entry`, `struct ice_flow_prof`, `struct ice_rss_raw_cfg`, `struct ice_rss_hash_cfg`, and `struct ice_rss_cfg`.

The public API includes profile/entry management, field setters, RSS add/remove/replay/get functions, AVF RSS conversion, symmetry toggling, and raw RSS symmetry update.

## Control Flow

Callers describe a packet shape by setting `ice_flow_seg_info.hdrs`, calling `ice_flow_set_fld()` for structured fields, or calling `ice_flow_add_fld_raw()` for raw byte fields. The populated segments are passed to `ice_flow_add_prof()`.

RSS callers fill `struct ice_rss_hash_cfg` with `addl_hdrs`, `hash_flds`, `hdr_type`, and `symm`, then call `ice_add_rss_cfg()` or `ice_rem_rss_cfg()`.

Profiles can be associated with entries through `ice_flow_add_entry()` and removed through `ice_flow_rem_entry()`. `ICE_FLOW_ENTRY_HNDL()` and `ICE_FLOW_ENTRY_PTR()` convert between software pointers and `u64` handles.

## Dependencies

The header includes `<linux/net/intel/libie/pctype.h>`, `ice_flex_type.h`, and `ice_parser.h`. It depends on kernel bitmap, list, and fixed-width integer conventions inherited through those headers.

The APIs use `struct ice_hw`, `enum ice_block`, `struct ice_vsi`, `struct ice_parser_profile`, and flexible-pipeline types from `ice_flex_type.h`.

## Integration Points

`ice_flow.c` implements this interface. `ice_flex_pipe.c` consumes `struct ice_flow_prof` state during cleanup and provides the hardware profile operations called by `ice_flow.c`.

RSS control, VF/AVF configuration, Flow Director parser profile setup, and VSI teardown paths use this header to manipulate flow and RSS profiles without dealing directly with PTG/VSIG/TCAM details.

## Risks

The field enum cannot exceed 64 entries without changing all `u64` bitmap users. Adding new fields requires updates in `ice_flow.c` field metadata and extraction logic.

Header flags combine independent protocol classes and special modifiers. Invalid combinations are rejected later, so callers should set the most specific valid header combination.

Pointer-derived entry handles are fast but not self-validating. Callers must not reuse handles after removal.

RSS header type `ICE_RSS_ANY_HEADERS` expands into multiple concrete configurations in implementation, so add/remove logic must keep outer and inner cases synchronized.

## Test and Build Signals

Compilation should catch field-count overflow through the static assertion and catch missing enum handling through warnings only if switch coverage is maintained.

Functional tests should verify that each exported hash macro produces expected RSS profile fields and that field setters result in valid extraction sequences.

Header changes should be built with `ice_flow.c` and `ice_flex_pipe.c` together because this header is their shared contract.
