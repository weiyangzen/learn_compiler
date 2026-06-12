# Research: sources/linux/net/bridge/netfilter/ebt_ip6.c

## Purpose
This file implements the legacy ebtables `ip6` match for IPv6 bridge frames. It matches traffic class, source and destination IPv6 masks, next header, transport ports, and ICMPv6 type/code ranges.

## Important APIs/data structures
The module registers `struct xt_match ebt_ip6_mt_reg` and consumes `struct ebt_ip6_info`. It uses `struct ipv6hdr`, `ipv6_get_dsfield()`, `ipv6_masked_addr_cmp()`, `ipv6_skip_exthdr()`, and a local `union pkthdr` for ports and ICMPv6 fields.

## Control flow
The match reads the IPv6 header, evaluates traffic class and masked addresses, then walks extension headers to find the terminal next header when protocol matching is requested. If ports or ICMPv6 fields are requested, it reads the transport header at the computed offset and applies range checks with inversion. Rule validation requires IPv6 EtherType, valid bitmasks, valid port protocols, and ordered ranges.

## Dependencies
It depends on xtables, bridge ebtables, IPv6 parsing helpers, DS field helpers, protocol constants, and UAPI `ebt_ip6.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_IP6`, which also depends on IPv6 in Kconfig. It is invoked from the legacy ebtables core for bridge-family IPv6 rules.

## Risks
Extension-header parsing can fail, in which case the match returns false. Port matching must be limited to transport protocols with compatible headers. ICMPv6 matching requires explicit non-inverted ICMPv6 protocol selection. Truncated packets must not be read directly.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_IP6` and IPv6. Runtime tests should include traffic class, masked IPv6 addresses, extension headers, TCP/UDP/UDPLite/SCTP/DCCP port ranges, ICMPv6 ranges, inversion, invalid protocols, invalid ranges, and truncated packets.
