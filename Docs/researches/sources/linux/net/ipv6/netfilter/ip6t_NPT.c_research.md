# Research: sources/linux/net/ipv6/netfilter/ip6t_NPT.c

## Purpose
`ip6t_NPT.c` implements the legacy xtables IPv6 stateless Network Prefix Translation targets `SNPT` and `DNPT` for RFC 6296-style prefix mapping.

## Important APIs/Data Structures
The module registers two `struct xt_target` entries using `xt_register_targets`. Rule data is `struct ip6t_npt_tginfo`, containing source/destination prefixes, prefix lengths, and a kernel-computed checksum adjustment. Packet helpers modify `struct ipv6hdr` addresses and inspect bounced ICMPv6 embedded IPv6 headers.

## Control Flow
`ip6t_npt_checkentry` validates prefix lengths up to 64 bits, ensures masked-off prefix bits are zero, and computes checksum adjustment from source and destination prefixes. `ip6t_npt_map_pfx` overwrites the selected prefix bits and adjusts a 16-bit word to keep transport checksums neutral. `SNPT` maps the packet source address and may rewrite the embedded destination in ICMPv6 errors. `DNPT` maps the destination address and may rewrite the embedded source in ICMPv6 errors. Both drop and send ICMPv6 parameter-problem when checksum-neutral mapping cannot be represented.

## Dependencies
Dependencies include IPv6 address helpers, ICMPv6 error helpers, checksum routines, netfilter IPv6 hook constants, `ip6t_NPT.h`, and xtables target registration.

## Integration Points
Both targets are restricted to the `mangle` table. `SNPT` is valid on `LOCAL_IN` and `POST_ROUTING`; `DNPT` is valid on `PRE_ROUTING` and `LOCAL_OUT`. Kconfig builds it via `CONFIG_IP6_NF_TARGET_NPT`, and module aliases support `ip6t_SNPT` and `ip6t_DNPT` autoloading.

## Risks
Prefix validation and checksum-neutral adjustment are correctness-critical. ICMPv6 bounced header rewriting uses `skb_header_pointer`; when it reads into a stack copy, changes to the copy do not alter the skb, so only directly accessible embedded headers are effectively rewritten. Mapping failure intentionally drops the packet.

## Test/Build Signals
Build signals include target registration for `SNPT` and `DNPT`. Runtime signals include rule insertion rejecting bad prefix lengths or non-zero host bits, translated IPv6 prefixes with valid transport checksums, and ICMPv6 parameter-problem output on unrepresentable mappings.
