# Research: sources/linux/include/net/rpl.h

## Purpose
Declares IPv6 RPL initialization hooks and RPL source-routing-header compression/decompression helpers.

## Important APIs/Data Structures
`rpl_init`, `rpl_exit`, `ipv6_rpl_srh_decompress`, and `ipv6_rpl_srh_compress`, with config-dependent init/exit stubs.

Source inventory: 0 structs, 0 enums, 0 callback typedefs, 0 macros, and 4 function declarations or inline helpers. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `rpl_init`, `rpl_exit`, `ipv6_rpl_srh_decompress`, `ipv6_rpl_srh_compress`.

## Control Flow
When RPL support is enabled, init/exit register the feature and callers compress or decompress IPv6 RPL SRH addresses between wire and expanded forms.

## Dependencies
The header includes `<linux/rpl.h>`. Its include guard is `_NET_RPL_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#if `.

## Integration Points
Used by IPv6 RPL routing-header processing and config-gated RPL module setup.

## Risks
Compression parameters include address prefixes and counts; off-by-one errors can corrupt IPv6 routing headers. Disabled-config stubs must preserve callers' build behavior.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/rpl.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
