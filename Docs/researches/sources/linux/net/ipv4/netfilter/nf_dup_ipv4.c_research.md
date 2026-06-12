# Research: sources/linux/net/ipv4/netfilter/nf_dup_ipv4.c

## Purpose
Implements IPv4 packet duplication support for netfilter targets such as TEE/nft dup. It clones a packet, routes the clone to an alternate gateway/output interface, and sends it while allowing the original packet to continue.

## Important APIs/Data Structures
Exports `nf_dup_ipv4(struct net *net, struct sk_buff *skb, unsigned int hooknum, const struct in_addr *gw, int oif)`. Internal helper `nf_dup_ipv4_route` builds a `flowi4`, obtains an `rtable`, and attaches the route to the clone.

## Control Flow
`nf_dup_ipv4` disables bottom halves, avoids recursive duplication with `current->in_nf_duplicate`, copies the skb atomically, resets conntrack state when enabled, forces DF, decrements TTL for prerouting/input clones, routes the copy to the gateway with known-next-hop semantics, then sends it via `ip_local_out` under the duplicate recursion guard. Routing failure frees the clone.

## Dependencies
Depends on IPv4 routing, skb cloning, conntrack reset/untracked markers when enabled, IP output, checksum/header behavior, and netfilter hook numbers.

## Integration Points
Called by generic duplicate/TEE-style netfilter targets and selected by nf_tables duplicate support. `ip_tables.c` also accounts for duplicate recursion in its jumpstack handling via `current->in_nf_duplicate`.

## Risks
Duplicate recursion can loop without the guard. TTL decrement is needed to reduce forwarding loops for ingress clones. Conntrack must be detached so duplicates do not affect original connection accounting. Route lookup uses gateway as destination and optional oif; wrong route setup sends clones to the wrong device.

## Test/Build Signals
Tests should duplicate packets from prerouting/input/output contexts, verify original verdict continues, clone TTL/DF behavior, conntrack untracked state, recursion prevention, oif-specific routing, and cleanup on route failure.
