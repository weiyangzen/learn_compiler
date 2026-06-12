# Research: sources/linux/net/netfilter/xt_realm.c

## Purpose
`xt_realm.c` implements the `realm` match, filtering packets by routing realm metadata.

## Important APIs/data structures
The match consumes `struct xt_realm_info`, with an ID, mask, and inversion flag. `realm_mt()` reads route metadata from the skb destination and compares the masked realm. `realm_mt_reg` registers the match.

## Control flow
Packet matching obtains route realm/classification metadata, masks it, compares it to the configured ID, and applies inversion. The module has no private state.

## Dependencies
Dependencies include x_tables and routing destination realm metadata.

## Integration points
The module exposes `ipt_realm`. It links policy routing realm assignments with iptables rules.

## Risks
Realm metadata is route dependent and may be absent before route lookup. Changes in routing policy can change match behavior without rule changes.

## Test/build signals
Build requires routing realm support and xtables. Tests should cover matching/non-matching realms, masks, inversion, packets without destination metadata, and hook positions before and after route lookup.
