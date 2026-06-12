# Research: sources/linux/net/netfilter/nf_tables_offload.c

## Purpose
`nf_tables_offload.c` translates eligible nftables netdev ingress rules into flow offload rules for TC flower-capable devices or indirect flow block devices. It manages offload rule creation, block bind/unbind, commit/abort handling for nftables transactions, stats retrieval, and cleanup when netdevices disappear.

## Important APIs/Data Structures
- `nft_flow_rule_create()` builds `struct nft_flow_rule` from a rule by invoking each expression's `.offload` callback.
- `nft_flow_rule_destroy()` releases flow actions and device references.
- `struct nft_offload_ctx` tracks dependency state, net namespace, and register metadata used by expression offload callbacks.
- `nft_chain_offload_support()` validates that a base chain can be offloaded: netdev family, ingress hook, valid priority, and TC setup support.
- `nft_flow_rule_offload_commit()` and `nft_flow_rule_offload_abort()` synchronize offload state with nftables transaction commits.

## Control Flow
Rule creation first counts offload actions, allocates a `flow_rule`, then evaluates every expression's offload callback. VLAN key normalization is applied after expression translation, and the resulting protocol is taken from dependency tracking. Chain offload binds flow blocks through direct `ndo_setup_tc()` or indirect device offload. On commit, new hardware-offload chains bind blocks, deleted chains unbind, new rules install `FLOW_CLS_REPLACE`, and deleted rules issue `FLOW_CLS_DESTROY`. On failure, the abort path walks prior transactions in reverse to restore previous offload state.

## Dependencies
The file uses `net/flow_offload.h`, `net/pkt_cls.h`, nftables internals, flow block callbacks, TC setup commands, and netdevice notifier infrastructure. Expression-specific offload support is supplied by expression ops such as cmp and bitwise.

## Integration Points
`nft_flow_rule_stats()` asks devices for rule stats and feeds them back into expressions with `.offload_stats`. `nft_offload_init()` registers a netdevice notifier that unbinds offloaded chains on `NETDEV_UNREGISTER`. Commit/abort hooks are called by nftables transaction processing outside this file.

## Risks
Only netdev ingress chains with accept policy are supported for binding. Rule replacement and non-append insertion are rejected for offloaded chains. Offload rollback is sensitive to transaction ordering. Indirect offload cleanup must take `commit_mutex` before manipulating flow block callback lists. Device unregister races are mitigated through the notifier and mutex, but missing cleanup would leave device callbacks stale.

## Test/Build Signals
Build requires nftables offload and flow offload support. Useful runtime tests include creating netdev ingress chains with `NFT_CHAIN_HW_OFFLOAD`, adding supported/unsupported expressions, forcing commit failure to exercise abort rollback, reading rule stats, and unregistering a netdevice with offloaded chains attached.
