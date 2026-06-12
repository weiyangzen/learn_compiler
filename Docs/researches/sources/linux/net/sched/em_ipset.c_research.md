# Research: sources/linux/net/sched/em_ipset.c

## Purpose
`em_ipset.c` implements `TCF_EM_IPSET`, an extended match that tests IPv4 or IPv6 packets against a configured ipset using the netfilter ipset API.

## Important APIs and Data Structures
- `em_ipset_ops` registers the ematch kind.
- User data is `struct xt_set_info`, copied into ematch private storage after validating the ipset index.
- Matching uses `struct ip_set_adt_opt`, `struct xt_action_param`, and `struct nf_hook_state`.

## Control Flow
`em_ipset_change()` requires exact `xt_set_info` size, obtains an ipset reference with `ip_set_nfnl_get_byindex()`, and stores a private copy. On allocation failure it releases the ipset reference. `em_ipset_match()` checks the packet protocol, pulls enough IPv4 or IPv6 network header, initializes ipset options from `xt_set_info`, temporarily pulls the skb to network offset, resolves input device under RCU, and calls `ip_set_test()`. It restores the skb data pointer before returning. Destruction releases the ipset reference and frees private data.

## Dependencies
This file depends on netfilter ipset APIs, `xt_set_info`, IPv4/IPv6 header definitions, skb protocol helpers, RCU device lookup, and TC ematch core APIs.

## Integration Points
The module bridges TC ematch expressions to netfilter ipset state. It uses `em->net` supplied by the ematch core, so ipset references and device lookup are network-namespace aware.

## Risks
The match mutates skb head position with `skb_pull()`/`skb_push()` around `ip_set_test()`, so balanced restoration is critical. Only IPv4 and IPv6 are supported. The configured ipset must remain referenced until destroy. Device semantics depend on `skb_iif`, `skb->dev`, and the ipset dimensions/flags supplied by user space.

## Test/Build Signals
Build requires ipset/netfilter support and successful registration of `TCF_EM_IPSET`. Runtime tests should cover invalid data length, missing set index, IPv4 and IPv6 set matches, unsupported protocols, namespace-specific set references, destroy reference release, and compound ematch expressions.
