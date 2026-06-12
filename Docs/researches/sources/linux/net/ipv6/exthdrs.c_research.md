# Research: sources/linux/net/ipv6/exthdrs.c

## Purpose
`exthdrs.c` handles IPv6 hop-by-hop, destination, routing, Segment Routing, RPL source routing, and outbound extension-header construction. It validates inbound TLVs, applies configured option count/length limits, processes special options such as Router Alert, IOAM, Jumbo Payload, CALIPSO, and Mobile IPv6 HAO, and registers inbound extension-header protocols.

## Important APIs/data structures
Important entry points are `ipv6_parse_hopopts()`, `ipv6_push_nfrag_opts()`, `ipv6_push_frag_opts()`, `ipv6_dup_options()`, `ipv6_renew_options()`, `__ipv6_fixup_options()`, and `__fl6_update_dst()`. It uses `struct inet6_skb_parm` for parsed offsets/flags, `struct ipv6_txoptions` for outbound options, and `struct inet6_protocol` registrations for routing, destination options, and No Next Header.

## Control flow
Inbound destination and hop-by-hop handlers first ensure the full extension header is present, enforce sysctl max length/count, parse TLVs, and either advance `skb->transport_header` or drop/send ICMP parameter problems. Routing header handling dispatches SRH type 4 and RPL type 3 to specialized handlers, otherwise validates source-route permissions and swaps destination addresses for accepted route types. Outbound helpers push routing, destination, and hop options in the correct pre/post-fragment positions and adjust flow destinations for source routing.

## Dependencies
The file depends on IPv6 protocol registration, ICMPv6, address configuration, Segment Routing/HMAC, RPL helpers, IOAM, CALIPSO validation, optional Mobile IPv6/XFRM checks, routing lookup, and skb checksum update helpers.

## Integration points
It registers handlers through `inet6_add_protocol()` during `ipv6_exthdrs_init()`. Transport/datagram and routing code call the exported option-copy/push/update helpers, while `calipso.c` and IOAM/SRv6 modules provide option-specific validation or mutation logic.

## Risks
Extension-header parsing is attack-facing; length, padding, count, and option-action handling must prevent overreads, reflection amplification, and unbounded work. SRH/RPL handlers mutate destination addresses and reroute packets, so loopback recursion, hop-limit decrementing, and checksum updates are critical.

## Test/build signals
Build signals are registration for `IPPROTO_ROUTING`, `IPPROTO_DSTOPTS`, and `IPPROTO_NONE`. Tests should cover malformed TLV padding/length, sysctl option limits, Router Alert, Jumbo, CALIPSO, IOAM, SRH/RPL enabled and disabled paths, Mobile IPv6 HAO when configured, and outbound option renewal/push ordering.
