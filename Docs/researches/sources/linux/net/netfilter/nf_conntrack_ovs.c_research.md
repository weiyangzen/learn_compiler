# Research: sources/linux/net/netfilter/nf_conntrack_ovs.c

## Purpose
This file provides connection-tracking helper utilities used by Open vSwitch and TC conntrack paths outside the normal netfilter hook pipeline. It lets those callers invoke conntrack helpers, attach helpers to connections, trim packets to network-layer length, and perform IPv4/IPv6 defragmentation before conntrack processing.

## Important APIs/Data Structures
- `nf_ct_helper()` runs the helper assigned in `struct nf_conn_help`, validates L3/L4 compatibility, and applies TCP sequence adjustment when helpers have changed payload length.
- `nf_ct_add_helper()` resolves and pins a named helper, adds a helper extension to a conntrack, and optionally pins the NAT helper.
- `nf_ct_skb_network_trim()` trims link padding based on IPv4 total length or IPv6 payload length, including hop-by-hop length validation.
- `nf_ct_handle_fragments()` defragments IPv4 or IPv6 packets for a conntrack zone and returns MRU/protocol updates.

## Control Flow
`nf_ct_helper()` exits early for related replies, missing helper state, L3 mismatch, or L4 mismatch. For IPv4 it derives `protoff` from `ip_hdrlen()`. For IPv6 it skips extension headers and refuses non-first fragments. It then calls `helper->help()` and, on success, applies `nf_ct_seq_adjust()` if `IPS_SEQ_ADJUST_BIT` is set.

Fragment handling branches by family. IPv4 clears `IPCB`, disables bottom halves around `ip_defrag()`, and records `frag_max_size`. IPv6 clears `IP6CB`, calls `nf_ct_frag6_gather()`, frees the skb on non-`-EINPROGRESS` errors, updates next header and MRU, then clears skb hash and sets `ignore_df`.

## Dependencies
The file depends on conntrack helper, sequence adjustment, IPv4 defrag, optional IPv6 defrag, IPv6 extension-header parsing, and skb checksum trimming APIs.

## Integration Points
All four functions are `EXPORT_SYMBOL_GPL` and are intended for OVS/TC conntrack integration. NAT integration is conditional on `CONFIG_NF_NAT`.

## Risks
Callers must ensure skb network headers are valid and pulled as documented. IPv6 defrag can steal or free the skb, so callers must honor `-EINPROGRESS` and other error returns. Helper invocation on non-IP families drops and warns.

## Test/Build Signals
Build coverage depends on OVS/TC conntrack users and optional IPv6 defrag/NAT configs. Runtime signals include helper verdicts, sequence-adjust drops, defrag errors, and packet length/checksum correctness after trimming.
