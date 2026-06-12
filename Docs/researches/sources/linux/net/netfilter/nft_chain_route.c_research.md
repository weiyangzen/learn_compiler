# Research: sources/linux/net/netfilter/nft_chain_route.c

## Purpose
`nft_chain_route.c` registers nftables `route` chain types for local-output routing decisions. It re-evaluates routing when nftables rules alter fields that affect route selection, such as addresses, marks, TOS, hop limit, or IPv6 flow label.

## Important APIs/Data Structures
- `nf_route_table_hook4()` handles IPv4 local-out route chains.
- `nf_route_table_hook6()` handles IPv6 local-out route chains.
- `nf_route_table_inet()` dispatches inet family packets to the IPv4 or IPv6 route hook.
- `nft_chain_route_ipv4`, `nft_chain_route_ipv6`, and `nft_chain_route_inet` register `NFT_CHAIN_T_ROUTE` for `NF_INET_LOCAL_OUT`.

## Control Flow
The IPv4 hook saves source, destination, mark, and TOS, evaluates the nft chain, and if the packet is accepted and any saved routing field changed, calls `ip_route_me_harder()`. The IPv6 hook similarly saves source, destination, mark, hop limit, and the first 32-bit word containing version/priority/flow label, then calls `nf_ip6_route_me_harder()` if needed. The inet hook dispatches by `state->pf`.

## Dependencies
The file depends on nftables core, IPv4/IPv6 packet-info helpers, and route recalculation helpers from the networking stack.

## Integration Points
`nft_chain_route_init()` and `nft_chain_route_fini()` are called from nftables core module setup/teardown. Route chains are available to userspace for local-output packet mangling that may affect routing.

## Risks
Route recalculation only occurs after an `NF_ACCEPT` result. If route helpers return errors, the hook converts them to drop errors. IPv6 change detection intentionally includes the first header word, so priority or flow label changes trigger reroute. Inet route support assumes IPv4/IPv6 hooks are available when those families are configured.

## Test/Build Signals
Tests should modify IPv4 source/destination/TOS/mark and IPv6 addresses/hop-limit/flow-label/mark in local-out route chains and verify reroute or drop-on-error behavior. Build coverage varies with IPv4, IPv6, and inet nftables configuration.
