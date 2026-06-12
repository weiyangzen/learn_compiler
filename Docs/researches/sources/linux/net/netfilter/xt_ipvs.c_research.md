# Research: sources/linux/net/netfilter/xt_ipvs.c

## Purpose
`xt_ipvs.c` implements the `ipvs` match, allowing rules to match packets associated with IP Virtual Server connection state and service properties.

## Important APIs/data structures
The match consumes `struct xt_ipvs_mtinfo`, whose flags select IPVS connection presence, protocol, virtual and forwarded addresses/ports, direction, and method/status properties. `ipvs_mt_addrcmp()` handles masked address comparison; `ipvs_mt()` performs the main evaluation; `ipvs_mt_check()` validates flags.

## Control flow
Rule insertion rejects unsupported flags. At packet time, the match obtains IPVS connection context from IPVS/netfilter helpers, then evaluates only requested predicates and applies configured inversion bits.

## Dependencies
Dependencies include x_tables, IPVS connection metadata APIs, IPv4/IPv6 address comparison helpers, and netfilter packet context.

## Integration points
Aliases `ipt_ipvs` and `ip6t_ipvs` expose the match. The module is the iptables bridge into IPVS load-balancer state.

## Risks
Behavior depends on IPVS metadata being available at the hook where the rule runs. Direction and tuple semantics must track IPVS internals exactly, and systems without active IPVS state will not match most predicates.

## Test/build signals
Build requires IPVS support and xtables. Tests should cover packets with and without IPVS state, virtual and forwarded address/port predicates, protocol and direction matching, inversion, IPv4/IPv6 masks, and invalid flag rejection.
