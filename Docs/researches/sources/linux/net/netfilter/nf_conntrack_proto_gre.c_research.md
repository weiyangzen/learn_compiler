# Research: sources/linux/net/netfilter/nf_conntrack_proto_gre.c

## Purpose
This file implements GRE tuple extraction, timeout handling, and PPTP GRE keymap support for conntrack. It distinguishes PPTP GRE flows using CallID/key fields and provides exported keymap helpers for the PPTP control helper.

## Important APIs/Data Structures
- `nf_ct_gre_keymap_add()` and `nf_ct_gre_keymap_destroy()` manage per-master GRE keymap entries stored in `struct nf_ct_pptp_master`.
- `gre_pkt_to_tuple()` extracts GRE/PPTP CallID into conntrack tuple keys and uses keymap lookup for the source key.
- `nf_conntrack_gre_packet()` refreshes unreplied/replied GRE timeouts and sets `IPS_ASSURED` after bidirectional traffic.
- `struct nf_gre_net` stores per-net keymap list and GRE timeout array.
- `nf_conntrack_l4proto_gre` registers GRE netlink tuple and timeout support.

## Control Flow
Keymap add rejects attempts to override an existing per-direction mapping unless it is the same retransmitted mapping. It allocates with `GFP_ATOMIC`, stores the tuple, and appends to the per-net list under `keymap_lock`. Destroy removes both direction entries with `list_del_rcu()` and `kfree_rcu()`.

Tuple extraction first reads the GRE base header. Non-PPTP or non-version-1 GRE falls back to zeroed tuple keys. PPTP GRE requires `GRE_PROTO_PPP`, records destination CallID, and looks up the source key in the RCU keymap list. Packet tracking initializes per-connection GRE timeouts before confirmation and uses the replied timeout plus `IPS_ASSURED` once `IPS_SEEN_REPLY` is set.

## Dependencies
Dependencies include GRE/PPTP headers, conntrack helper/core APIs, list/RCU primitives, spinlocks, per-net storage, and optional conntrack procfs/netlink/timeout support.

## Integration Points
PPTP control tracking calls the exported keymap APIs when creating and destroying GRE expectations. `nf_conntrack_proto.c` initializes GRE per-net state and dispatches GRE packets when `CONFIG_NF_CT_PROTO_GRE` is enabled.

## Risks
Keymap reads are RCU-protected while writes use a spinlock, so lifetime and removal ordering are critical. Non-PPTP GRE receives generic zero-key behavior, which may allow tuple clashes. PPTP NAT correctness depends on NAT hooks adjusting expectations before keymaps are installed.

## Test/Build Signals
Build depends on GRE protocol config and optional timeout/netlink/procfs config. Runtime tests should cover PPTP CallID mapping in both directions, keymap retransmission handling, destruction cleanup, replied timeout promotion, and non-PPTP GRE fallback behavior.
