# Research: sources/linux/net/ipv6/mcast_snoop.c

## Purpose
`mcast_snoop.c` provides a small exported validator for IPv6 MLD snooping users. It checks whether an skb contains a well-formed MLD query or report, positions the transport header at the ICMPv6/MLD header, and returns specific negative errors for malformed packets, non-MLD ICMPv6 packets, or non-ICMPv6 packets.

## Important APIs/Data Structures
The main API is `ipv6_mc_check_mld(struct sk_buff *skb)`, exported with `EXPORT_SYMBOL`. Internal helpers validate the IPv6 header, hop-by-hop extension header chain, ICMPv6 checksum, and MLD message body. The code relies on `struct ipv6hdr`, `struct mld_msg`, `struct mld2_query`, `struct mld2_report`, and skb helpers such as `pskb_may_pull`, `skb_set_transport_header`, `skb_checksum_trimmed`, and `skb_header_pointer` indirectly through MLD pull helpers.

## Control Flow
Validation is staged: `ipv6_mc_check_ip6hdr` confirms IPv6 version and payload length; `ipv6_mc_check_exthdrs` requires a hop-by-hop header and then ICMPv6 after extension skipping; `ipv6_mc_check_icmpv6` verifies checksum over the transport length; `ipv6_mc_check_mld_msg` dispatches by ICMPv6 MLD type. Query validation adds link-local source requirements and all-nodes destination checks for general queries.

## Dependencies
The file depends on IPv6 core header parsing, MLD definitions from `<net/mld.h>`, address helpers from addrconf/IPv6 code, and ICMPv6 pseudo-header checksum support from `<net/ip6_checksum.h>`.

## Integration Points
The exported `ipv6_mc_check_mld` is designed for multicast snooping code such as bridge or switch paths that need to inspect MLD without accepting malformed packets. Callers must set the skb network header before entry and honor the documented ownership note if checksum trimming returns a cloned skb internally.

## Risks
The validator is strict about hop-by-hop presence and link-local query source rules; callers expecting looser classification may treat valid-looking but non-compliant packets as malformed. Header pulling and checksum trimming must be used carefully because skb linearization or allocation failure can change return behavior.

## Test/Build Signals
Build signals are the exported symbol and successful compilation against IPv6, MLD, and checksum headers. Runtime signals include negative return codes `-EINVAL`, `-ENOMSG`, `-ENODATA`, and checksum failure paths, plus valid MLDv1/v2 query/report packets returning zero.
