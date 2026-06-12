# Research: sources/linux/include/net/netfilter/nf_nat.h

## Purpose
Declares the central NAT API used by conntrack and netfilter hooks to install source or destination translations, manipulate packet headers, register family NAT hooks, and translate ICMP error payloads.

## Important APIs/Data Structures
`enum nf_nat_manip_type` selects source or destination manipulation; `HOOK2MANIP()` maps hook numbers to NAT direction. `union nf_conntrack_nat_help` and `struct nf_conn_nat` store per-conntrack NAT helper state plus masquerade interface index when enabled. APIs include `nf_nat_setup_info()`, `nf_nat_alloc_null_binding()`, `nf_ct_nat_ext_add()`, `nfct_nat()`, family registration helpers, `nf_nat_packet()`, `nf_nat_manip_pkt()`, checksum recalculation, ICMP/ICMPv6 reply translation, `nf_nat_inet_fn()`, `nf_ct_nat()`, and `nf_nat_initialized()`.

## Control Flow
Control flow attaches a NAT extension to a conntrack, sets translation ranges during rule evaluation, registers NAT hook operations for IPv4/IPv6/inet, then applies translation in `nf_nat_packet()` or `nf_ct_nat()` as packets cross hooks. Packet manipulation updates addresses/ports and recalculates checksums; ICMP error packets receive inner header translation.

## Dependencies
Depends on conntrack core, conntrack extensions, tuple/status bits, PPTP helper state when enabled, netfilter IPv4 hook constants, UAPI NAT ranges, net devices, and sk_buffs.

## Integration Points
Used by NAT targets, nftables NAT expressions, masquerade/redirect helpers, conntrack helpers, and per-family netfilter hook registration. `nfct_nat()` bridges conntrack extension storage with NAT users.

## Risks
`HOOK2MANIP()` encodes hook semantics and must match netfilter routing order. Masquerade output-interface change detection only exists with `CONFIG_NF_NAT_MASQUERADE`; callers need fallback behavior. Checksum recalculation and ICMP inner translations are high-risk because malformed packet lengths can corrupt sk_buffs or produce invalid replies.

## Test/Build Signals
Build signals include `CONFIG_NF_NAT`, `CONFIG_NF_NAT_PPTP`, and masquerade combinations. Runtime signals include NAT status bits set for source/destination manipulations, correct packet and ICMP translations, clean family hook registration/unregistration, and output-interface change detection for masqueraded flows.
