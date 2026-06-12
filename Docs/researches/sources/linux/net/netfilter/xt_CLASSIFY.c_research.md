# Research: sources/linux/net/netfilter/xt_CLASSIFY.c

## Purpose
`xt_CLASSIFY.c` implements the `CLASSIFY` target that sets `skb->priority` for traffic-control qdisc classification.

## Important APIs/Data Structures
It uses `struct xt_classify_target_info`, whose `priority` field is copied directly into `skb->priority`.

## Control Flow
The target writes the configured priority and returns `XT_CONTINUE`. There is no custom checkentry; hook restrictions are encoded in the registration entries.

## Dependencies
The file depends on skb metadata, x_tables, IPv4/IPv6 netfilter hook definitions, and ARP netfilter support.

## Integration Points
It registers `CLASSIFY` for IPv4 and IPv6 at local-out, forward, and postrouting hooks, and for ARP at out and forward hooks.

## Risks
Priority changes affect downstream qdisc selection and are intentionally simple. The absence of checkentry means userspace must provide correctly sized target data.

## Test/Build Signals
Build with IPv4, ARP, and optional IPv6 table support. Test hook restrictions and observe qdisc classification changes after matching packets.
