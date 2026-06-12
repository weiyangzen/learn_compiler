# Research: sources/linux/net/netfilter/nf_tables_trace.c

## Purpose
`nf_tables_trace.c` constructs and sends nftables trace notifications over nfnetlink. It records packet, chain, rule, verdict, conntrack, device, and limited header data so userspace can observe rule traversal when tracing is enabled.

## Important APIs/Data Structures
- `DEFINE_STATIC_KEY_FALSE(nft_trace_enabled)` gates trace work from the datapath.
- `nft_trace_init()` initializes `struct nft_traceinfo` with base chain, trace flags, packet-dumped state, and a stable trace id.
- `nft_trace_notify()` builds the `NFT_MSG_TRACE` netlink message and sends it to `NFNLGRP_NFTRACE`.
- Helpers such as `nf_trace_fill_pkt_info()`, `nf_trace_fill_ct_info()`, and `nf_trace_fill_dev_info()` serialize packet metadata.

## Control Flow
The core evaluator calls `nft_trace_init()` once for a packet and later calls trace notification wrappers on rule, verdict, return, and policy events. `nft_trace_notify()` first checks for listeners, determines the chain to report from the current rule or base chain, sizes a netlink skb, emits trace attributes, optionally includes verdict and policy fields, and dumps packet metadata only once per trace sequence unless the packet was stolen.

## Dependencies
The file uses nfnetlink message helpers, nftables core structures, `nf_conntrack` hooks if present, skb header accessors, VLAN metadata, siphash, and static keys.

## Integration Points
`nf_tables_core.c` consumes `nft_trace_enabled`, calls `nft_trace_init()`, and invokes `nft_trace_notify()`. Userspace receives events through the nftables nfnetlink subsystem and `NFNLGRP_NFTRACE`.

## Risks
Trace messages are built in atomic context, so allocation failures silently skip notifications. Header dumps intentionally cap link, network, and transport bytes. `NF_STOLEN` packets cannot be safely inspected after verdict handling, so packet dumping is disabled for that path. Rule-to-chain recovery depends on the rule sentinel containing a valid chain pointer.

## Test/Build Signals
Build coverage includes static key export and optional conntrack fields. Runtime signals include nft trace monitor output for rule, return, and policy events; packets with VLAN tags; packets with and without conntrack; and stolen/drop verdict cases.
