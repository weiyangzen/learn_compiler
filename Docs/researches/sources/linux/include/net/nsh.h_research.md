# Research: sources/linux/include/net/nsh.h

## Purpose
Defines Network Service Header constants, metadata structs, the packed NSH header layout, and helper accessors/mutators for SKBs carrying NSH.

## Important APIs/Data Structures
`struct nshhdr`, `struct nsh_md1_ctx`, `struct nsh_md2_tlv`, bit masks for version/flags/TTL/length/SPI/SI, `nsh_hdr`, `nsh_hdr_len`, getter/setter helpers, `nsh_push`, and `nsh_pop`.

Source inventory: 3 structs, 0 enums, 0 callback typedefs, 22 macros, and 9 function declarations or inline helpers. Representative structs: `nsh_md1_ctx`, `nsh_md2_tlv`, `nshhdr`. Representative enums: none found in this header. Representative macros: `NSH_VER_MASK`, `NSH_VER_SHIFT`, `NSH_FLAGS_MASK`, `NSH_FLAGS_SHIFT`, `NSH_TTL_MASK`, `NSH_TTL_SHIFT`, `NSH_LEN_MASK`, `NSH_LEN_SHIFT`, `NSH_MDTYPE_MASK`, `NSH_MDTYPE_SHIFT`, plus 12 more. Representative functions/helpers: `nsh_hdr`, `nsh_hdr_len`, `nsh_get_ver`, `nsh_get_flags`, `nsh_get_ttl`, `nsh_set_flags_and_ttl`, `nsh_set_flags_ttl_len`, `nsh_push`, `nsh_pop`.

## Control Flow
Helpers treat the transport header as an NSH header, extract network-order fields through masks and shifts, update base fields, and push or pop encapsulation around an SKB in implementation code.

## Dependencies
The header includes `<linux/skbuff.h>`. Its include guard is `__NET_NSH_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by NSH tunnel/classifier/action code and any datapath needing service-function-chain metadata over SKBs.

## Risks
The header is packed and network-order. Incorrect length units, TTL bit placement, metadata type sizes, or SKB header pointer assumptions can corrupt encapsulated packets.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/nsh.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
