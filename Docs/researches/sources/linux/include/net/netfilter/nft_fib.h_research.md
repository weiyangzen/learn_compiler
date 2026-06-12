# Research: sources/linux/include/net/netfilter/nft_fib.h

## Purpose
Defines private state and helper functions for nftables FIB expressions that query routing results such as output interface, address type, and l3mdev context.

## Important APIs/Data Structures
`struct nft_fib` stores destination register, result flags, and input flags. `nft_fib_policy` validates netlink attributes. Inline helpers detect absent reverse-path-interface requests, decide when route lookups can be skipped for non-forward/pre-routing hooks, and fetch l3mdev master ifindex under RCU. APIs initialize, dump, validate, evaluate IPv4/IPv6 type or full expressions, and store results.

## Control Flow
Expression initialization parses requested FIB result and flags. At packet evaluation, helper logic decides whether lookup is meaningful for the current hook, performs family-specific FIB lookup or address-type evaluation, then stores the selected result into nft registers.

## Dependencies
Depends on nf_tables contexts, packet info, net devices, l3mdev helpers, RCU, and family-specific routing lookup implementations declared here.

## Integration Points
Used by nftables `fib` expressions in IPv4, IPv6, and inet rule families to make routing decisions part of firewall policy.

## Risks
FIB results are hook-sensitive; skipping lookup outside forward/pre-routing is intentional only when flags allow it. l3mdev master lookup requires RCU protection and valid input devices. Result storage must match register size and requested result type.

## Test/Build Signals
Runtime signals include expected nft fib matches for route type, output interface, and reverse path checks; validation should reject unsupported flag/result combinations.
