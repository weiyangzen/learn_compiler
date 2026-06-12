# Research: sources/linux/include/net/netfilter/ipv4/nf_defrag_ipv4.h

## Purpose
This header declares IPv4 defragmentation enable/disable hooks used by conntrack and netfilter users.

## Important APIs and Data Structures
The API consists of `nf_defrag_ipv4_enable(struct net *net)` and `nf_defrag_ipv4_disable(struct net *net)`.

## Control Flow
A netfilter user enables defrag for a net namespace before it needs whole IPv4 packets, then disables it when the user is removed or namespace exits.

## Dependencies
It depends on `struct net` and the IPv4 defrag implementation.

## Integration Points
It integrates conntrack/NAT and other netfilter modules with IPv4 fragment reassembly.

## Risks
Reference counting across multiple users must be correct; disabling too early can expose fragments to consumers expecting reassembled packets.

## Test and Build Signals
Build signal is IPv4 netfilter defrag compilation. Runtime signals include defrag hooks installed per namespace and removed only after last user.
