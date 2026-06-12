# Research: sources/linux/net/netfilter/nf_internals.h

## Purpose
`nf_internals.h` is a private Netfilter header for cross-file declarations and internal constants shared among core Netfilter implementation files.

## Important APIs/data structures
- `CTA_FILTER_F_*` bit definitions describe conntrack netlink tuple filter fields.
- `nf_queue_nf_hook_drop()` is declared for queue handling.
- `netfilter_log_init()` is declared for logging per-net initialization.
- `netfilter_lwtunnel_init()` and `netfilter_lwtunnel_fini()` are declared under `CONFIG_LWTUNNEL`.
- `nf_hook_entries_delete_raw()` and `nf_hook_entries_insert_raw()` expose raw hook-entry mutation used by NAT hook fanout.

## Control flow
This header has no runtime control flow. It centralizes declarations so implementation files can call internal functions without exporting public UAPI.

## Dependencies
It includes list, skb, and netdevice headers, and references `struct nf_hook_entries`, `struct nf_hook_ops`, and `struct net` through included kernel networking definitions.

## Integration points
`nf_log.c` includes this header for `netfilter_log_init()`. `nf_hooks_lwtunnel.c` includes it for lwtunnel init/fini declarations. `nf_nat_core.c` uses the raw hook-entry insertion/deletion declarations to install registered NAT rules into per-hook fanout arrays.

## Risks
Because this is internal glue, stale declarations can break builds across multiple Netfilter objects. The filter bit constants must stay aligned with conntrack netlink parsing users. Conditional lwtunnel declarations must match build configuration to avoid missing symbols or unused stubs.

## Test/build signals
The primary signal is compile coverage across Netfilter core, NAT, logging, queue, conntrack netlink, and lwtunnel configurations. There is no direct runtime test surface for the header itself.
