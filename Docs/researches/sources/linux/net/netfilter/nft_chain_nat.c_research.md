# Research: sources/linux/net/netfilter/nft_chain_nat.c

## Purpose
`nft_chain_nat.c` registers nftables `nat` chain types for IPv4, IPv6, and inet families. It adapts packets into nftables packet info and delegates NAT hook registration/unregistration to the nf_nat family helpers.

## Important APIs/Data Structures
- `nft_nat_do_chain()` is the common hook wrapper that calls `nft_do_chain()`.
- `nft_chain_nat_ipv4`, `nft_chain_nat_ipv6`, and `nft_chain_nat_inet` are `struct nft_chain_type` definitions with NAT type and supported NAT hooks.
- Family-specific `.ops_register` and `.ops_unregister` callbacks call `nf_nat_ipv4_*`, `nf_nat_ipv6_*`, or `nf_nat_inet_*` helpers.

## Control Flow
On module init, enabled NAT chain types are registered. The hook wrapper initializes generic packet info, sets IPv4 or IPv6 packet info for those families, then evaluates the nft chain. On exit, registered chain types are unregistered in the configured family set.

## Dependencies
The file depends on nftables core, nf_nat registration helpers, and optional IPv4/IPv6/inet nftables configuration.

## Integration Points
Userspace can create nftables base chains of type `nat` after registration. NAT-specific hook operation registration is delegated to nf_nat so the broader NAT subsystem can maintain its ordering and per-family state.

## Risks
The common hook wrapper only sets detailed packet info for IPv4 and IPv6; other families fall through with generic packet info. Correct NAT operation depends on nf_nat registration callbacks, not only nftables chain registration. Config-dependent registration order differs from exit order for enabled families.

## Test/Build Signals
Runtime tests should create prerouting, postrouting, local-in, and local-out NAT chains for IPv4/IPv6/inet where configured, verify packet evaluation reaches `nft_do_chain()`, and validate module aliases for chain autoloading.
