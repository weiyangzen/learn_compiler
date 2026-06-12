# Research: sources/linux/net/netfilter/xt_owner.c

## Purpose
`xt_owner.c` implements the `owner` match for locally generated packets, filtering by socket existence and socket file credentials such as UID and GID.

## Important APIs/data structures
The module consumes `struct xt_owner_match_info`, including UID/GID ranges and match/invert flags. `owner_check()` validates flags and hook placement. `owner_mt()` reads `skb->sk`, `sk_socket`, associated file credentials, and namespace context.

## Control flow
Rule insertion restricts the match to hooks where local socket ownership is meaningful and rejects unsupported flags. Packet matching handles socket-exists predicates, then safely reads socket and file pointers with `READ_ONCE()`, compares credentials against configured ranges, and applies inversion flags.

## Dependencies
Dependencies include x_tables, sockets, credentials, user namespaces, skbuff socket association, and net namespace checks.

## Integration points
Aliases `ipt_owner` and `ip6t_owner` expose the module. It is used for local egress policy by process identity.

## Risks
Forwarded packets usually lack meaningful owner data. Socket and file pointers may disappear as sockets close, so race-safe reads are essential. UID/GID interpretation depends on namespaces.

## Test/build signals
Build requires socket credential support and xtables. Tests should cover UID/GID ranges, socket-exists and no-socket cases, inversion, hook restrictions, closed-socket races, namespace behavior, and IPv4/IPv6 registration.
