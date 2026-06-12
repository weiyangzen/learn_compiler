# Research: sources/linux/include/net/netfilter/ipv6/nf_defrag_ipv6.h

## Purpose
This header declares IPv6 netfilter fragmentation support and per-namespace fragment control state.

## Important APIs and Data Structures
APIs include `nf_defrag_ipv6_enable()`, `nf_defrag_ipv6_disable()`, `nf_ct_frag6_init()`, `nf_ct_frag6_cleanup()`, and `nf_ct_frag6_gather()`. `struct nft_ct_frag6_pernet` stores an `inet_frags_ctl` pointer and a high-threshold value.

## Control Flow
Users enable IPv6 defrag per namespace, fragment code initializes global/pernet state, `nf_ct_frag6_gather()` reassembles skb fragments for a user, and cleanup tears state down when users or namespaces exit.

## Dependencies
It depends on IPv6 fragment machinery, sk_buffs, net namespaces, inet frags controls, and netfilter users.

## Integration Points
It integrates conntrack/NAT/nftables with IPv6 fragment reassembly before tuple inspection or rule evaluation.

## Risks
Fragment memory thresholds, namespace lifetime, and user reference counting are critical. Incorrect gather behavior can drop valid fragments or pass incomplete packets to conntrack.

## Test and Build Signals
Build signals are IPv6 netfilter defrag builds. Runtime signals include successful fragment gathering, pernet threshold enforcement, and clean init/cleanup.
