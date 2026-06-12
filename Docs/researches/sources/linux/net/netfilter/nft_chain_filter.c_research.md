# Research: sources/linux/net/netfilter/nft_chain_filter.c

## Purpose
`nft_chain_filter.c` registers default nftables `filter` chain types for IPv4, IPv6, ARP, inet, bridge, and netdev families depending on kernel configuration. It adapts family-specific hook state into `struct nft_pktinfo` and calls `nft_do_chain()`.

## Important APIs/Data Structures
- Family hook wrappers include `nft_do_chain_ipv4()`, `nft_do_chain_ipv6()`, `nft_do_chain_arp()`, `nft_do_chain_inet()`, `nft_do_chain_bridge()`, and `nft_do_chain_netdev()`.
- `nft_chain_filter_*` `struct nft_chain_type` instances define family, hook mask, hook functions, and default chain type.
- Netdev support uses `nf_tables_netdev_notifier` to add/remove per-device hook ops as devices register, unregister, or change name.

## Control Flow
Init first registers netdev chain support and its notifier, then registers enabled family chain types. Each hook wrapper sets base packet info and family-specific parsed packet metadata before entering `nft_do_chain()`. Inet ingress rewrites the hook state from netdev ingress to IPv4 or IPv6 ingress based on `skb->protocol`. Netdev notifier handling walks nftables tables and base chains under `commit_mutex`, matching configured interface names to live devices and registering or unregistering cloned `nf_hook_ops`.

## Dependencies
The file depends on nftables core, family-specific packet-info helpers, netdevice notifier infrastructure, and optional configuration symbols for each family.

## Integration Points
`nft_chain_filter_init()` and `nft_chain_filter_fini()` are called by the nftables core module. Registered chain types allow userspace to create base chains of type `filter`. Netdev/inet ingress chains integrate with device lifecycle so hooks follow matching interface names.

## Risks
Netdev registration failure returns `NOTIFY_BAD` and can affect device event handling. Interface rename handling must register matching new names before unregistering old nonmatching hooks. Packet parsing failures on inet ingress drop packets for malformed IPv4/IPv6 ingress frames. Bridge/netdev wrappers must safely classify unknown ethertypes as unspecified.

## Test/Build Signals
Build variants should cover each enabled family. Runtime checks include creating filter base chains for all configured families/hooks, exercising inet ingress for IPv4/IPv6/unknown protocols, bridge classification, netdev chain attachment across device register/unregister/rename, and dormant table behavior.
