# Research: sources/linux/net/netfilter/xt_mac.c

## Purpose
`xt_mac.c` implements the `mac` match for Ethernet source MAC addresses.

## Important APIs/data structures
The match consumes `struct xt_mac_info`, containing a source MAC address and inversion flag. `mac_mt()` evaluates the skb MAC header. `mac_mt_reg[]` registers IPv4 and IPv6 entries for hooks where source MAC metadata is expected.

## Control flow
Packet matching checks for a valid Ethernet header, compares the source address with the configured address, and applies inversion. There is no private state.

## Dependencies
Dependencies include x_tables, Ethernet header helpers, skbuff MAC header metadata, and netfilter hook restrictions.

## Integration points
Aliases `ipt_mac` and `ip6t_mac` expose the match. It brings layer-2 source identity into iptables rules.

## Risks
MAC headers are unavailable on some hooks, tunnel types, or non-Ethernet devices. It only matches source MAC and is meaningful mostly near ingress.

## Test/build signals
Build requires Ethernet and xtables support. Tests should cover matching and non-matching source addresses, inversion, packets without valid MAC headers, non-Ethernet devices, and IPv4/IPv6 insertion.
