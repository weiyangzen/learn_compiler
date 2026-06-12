# Research: sources/linux/include/net/gre.h

## Purpose
Defines GRE header formats, protocol handler registration, parsing, device identification helpers, flag conversion, header length calculation, and transmit header construction.

## Important APIs/Data Structures
`gre_base_hdr` and `gre_full_hdr` describe minimal and extended GRE headers. `struct gre_protocol` provides packet and error handlers registered by GRE version. Helpers include `gre_add_protocol()`, `gre_del_protocol()`, `gre_parse_header()`, `gre_calc_hlen()`, flag conversion functions, and `gre_build_header()`.

## Control Flow
Transmit code computes GRE length from tunnel flags, pushes the header, writes flags/protocol, and conditionally appends checksum, key, and sequence fields from the end of the header backward. Receive code registers handlers per GRE version and parses incoming headers into tunnel packet info.

## Dependencies
Depends on sk_buffs, IP tunnel flags, checksum helpers reachable through tunnel/skb includes, and net_device link kind checks.

## Integration Points
Integrates with gretap/ip6gretap devices, IP tunnel infrastructure, skb GSO flags for GRE checksum handling, and protocol demultiplexing for Cisco GRE and PPTP versions.

## Risks
Header construction depends on matching `hdr_len` to the supplied flags. Checksum behavior changes for GRE GSO and CHECKSUM_PARTIAL packets. Flag conversion must stay synchronized with IP tunnel flag bit definitions.

## Test/Build Signals
Signals include GRE tunnel transmit/receive, checksum offload paths, keyed and sequenced GRE packets, gretap device creation/detection, and protocol registration/unregistration.
