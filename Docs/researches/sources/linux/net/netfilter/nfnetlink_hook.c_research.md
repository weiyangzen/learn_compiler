# Research: sources/linux/net/netfilter/nfnetlink_hook.c

## Purpose
`nfnetlink_hook.c` implements an nfnetlink introspection subsystem that dumps registered netfilter hooks. It reports hook number, priority, function/module names when kallsyms is available, and structured owner information for nftables chains, nft flowtables, and BPF hooks.

## Important APIs/Data Structures
- `nfnl_hook_get()` handles dump-only `NFNL_MSG_HOOK_GET` requests.
- `struct nfnl_dump_hook_data` stores selected hook, optional netdev name, and the hook head pointer used for dump consistency.
- `nfnl_hook_entries_head()` resolves the hook entry array for IPv4, IPv6, ARP, bridge, or netdev ingress/egress.
- `nfnl_hook_dump_one()` serializes one `struct nf_hook_ops`.

## Control Flow
GET requires `NFNLA_HOOK_HOOKNUM` and only supports dump mode. Dump start validates hook number and optional netdev name, captures the current hook head pointer, and stores context in `cb->data`. The dump callback resolves hook entries under RCU, checks consistency with the original head pointer, iterates hook ops from `cb->args[0]`, and emits one multipart message per hook.

## Dependencies
The file depends on nfnetlink, netfilter hook storage, netdevice lookup for netdev hooks, nftables activity checks, optional BPF link support, and optional kallsyms formatting.

## Integration Points
It registers `NFNL_SUBSYS_HOOK` and uses the generic nfnetlink dispatcher with an RCU callback. For nftables hooks it includes table, chain, and family; for nft flowtables it includes table and flowtable name; for BPF it includes program id when configured.

## Risks
Netdev hook dumps require a device name for `NFPROTO_NETDEV`. Hook arrays can change during a dump, so `cb->seq` is advanced when consistency changes are detected. Names from kallsyms are best-effort. Unsupported families or hook numbers return protocol or argument errors.

## Test/Build Signals
Tests should request dumps for IPv4/IPv6/bridge/ARP/netdev hooks, include and omit required netdev names, and verify nftables/BPF/flowtable metadata when such hooks exist. Build variants with and without `CONFIG_KALLSYMS`, ingress/egress, bridge, ARP, and BPF support alter output.
