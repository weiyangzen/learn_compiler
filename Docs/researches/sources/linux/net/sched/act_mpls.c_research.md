# Research: sources/linux/net/sched/act_mpls.c

## Purpose
`act_mpls.c` implements tc MPLS packet manipulation actions: pop, push, MAC push, modify, and decrement TTL. It lets classifiers change MPLS label stack entries while preserving tc action control-flow semantics.

## Important APIs/Data Structures
The action is registered as `act_mpls_ops` with kind `mpls` and ID `TCA_ID_MPLS`. Per-action mutable configuration is held in RCU-managed `struct tcf_mpls_params`, including `tcfm_action`, label, traffic class, TTL, BOS, protocol, and tc control action.

Important functions include `tcf_mpls_get_lse()`, `tcf_mpls_act()`, `valid_label()`, `tcf_mpls_init()`, `tcf_mpls_dump()`, and `tcf_mpls_offload_act_setup()`. Packet work delegates to MPLS helpers such as `skb_mpls_pop()`, `skb_mpls_push()`, `skb_mpls_update_lse()`, and `skb_mpls_dec_ttl()`.

## Control Flow
Initialization parses `TCA_MPLS_*` attributes, creates or replaces an action, validates the requested MPLS operation, applies action-specific attribute constraints, computes a default TTL for push when needed, validates the tc control action, and RCU-swaps the parameter block.

At runtime, `tcf_mpls_act()` updates stats, pushes the MAC header back on ingress so MPLS helpers see expected skb layout, reads parameters under RCU, dispatches by MPLS action, and pulls the MAC header back before returning. Any helper failure records a drop and returns `TC_ACT_SHOT`.

## Dependencies
The file depends on MPLS core helpers, VLAN helper functions for `MAC_PUSH` with hw-accelerated VLAN tags, tc action registration, per-network action state, netlink validation, RCU, and flow action offload definitions.

## Integration Points
User space configures it through `TCA_MPLS_PARMS` plus operation-specific attributes. Hardware offload maps push, pop, and modify to `FLOW_ACTION_MPLS_PUSH`, `FLOW_ACTION_MPLS_POP`, and `FLOW_ACTION_MPLS_MANGLE`; `dec_ttl` and `mac_push` explicitly reject offload. The module soft-depends on `mpls_gso`.

## Risks
MPLS operations are sensitive to skb data pointer placement, MAC length, VLAN acceleration state, and protocol fields. Attribute validation prevents invalid combinations, but modify still requires enough packet data to pull the MPLS header. Default TTL depends on `CONFIG_MPLS` and `net->mpls.default_ttl`, so behavior differs across builds. Offload support is intentionally narrower than software support.

## Test/Build Signals
Build signals include successful compilation with MPLS headers and module soft dependency resolution. Runtime tests should cover each action, invalid label and protocol combinations, default TTL behavior, VLAN-tagged `mac_push`, ingress skb layout restoration, drop stats on malformed packets, dump round-trips, and offload setup rejection for unsupported modes.
