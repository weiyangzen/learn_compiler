# Research: sources/linux/net/sched/act_vlan.c

## Purpose
`act_vlan.c` implements tc VLAN and Ethernet header manipulation actions. It can pop, push, or modify VLAN tags, and it can pop or push Ethernet headers for L2 tunnel-style transformations.

## Important APIs/Data Structures
The action is registered as `act_vlan_ops`, kind `vlan`, ID `TCA_ID_VLAN`. Configuration lives in RCU-managed `struct tcf_vlan_params`, storing action mode, push VID, priority, protocol, Ethernet source/destination for push-eth, and the tc control action.

Important functions include `tcf_vlan_act()`, `tcf_vlan_init()`, `tcf_vlan_dump()`, `tcf_vlan_stats_update()`, `tcf_vlan_get_fill_size()`, and `tcf_vlan_offload_act_setup()`. Packet helpers include `skb_vlan_pop()`, `skb_vlan_push()`, `__skb_vlan_pop()`, `__vlan_hwaccel_put_tag()`, `skb_eth_pop()`, and `skb_eth_push()`.

## Control Flow
Initialization parses `TCA_VLAN_*` attributes, validates the requested VLAN mode, enforces required push VID or Ethernet addresses, validates VLAN ID range and protocol, creates or replaces the action, validates the tc control action, fills a parameter block, and RCU-swaps it under `tcf_lock`.

At runtime, `tcf_vlan_act()` updates stats, pushes the MAC header back on ingress before calling VLAN helpers, dispatches by configured action, handles modify by extracting either hw-accelerated or in-payload VLAN tags and re-inserting an updated hw-accelerated tag, restores ingress skb layout, resets MAC length, and returns the configured action. Helper errors record a drop and return `TC_ACT_SHOT`.

## Dependencies
The implementation depends on VLAN and Ethernet skb helpers, tc action APIs, netlink validation, RCU, per-network action registration, and flow action offload definitions.

## Integration Points
User space configures the action through `vlan` netlink attributes. Hardware offload maps modes to `FLOW_ACTION_VLAN_PUSH`, `FLOW_ACTION_VLAN_POP`, `FLOW_ACTION_VLAN_MANGLE`, `FLOW_ACTION_VLAN_POP_ETH`, or `FLOW_ACTION_VLAN_PUSH_ETH`. Dump and fill-size hooks expose configured VLAN attributes to tc.

## Risks
Ingress skb data pointer adjustment must always be restored outside the drop path; the drop path returns immediately after helpers fail. Modify is a no-op when no VLAN tag is present, which can be surprising. Push priority is always considered present for push, but optional for modify. VLAN protocol validation is limited to 802.1Q and 802.1AD for push/modify. Ethernet header push/pop has different packet-shape assumptions from VLAN tag operations.

## Test/Build Signals
Build signals include module compilation with VLAN helpers and action registration. Runtime tests should cover pop, push, modify on hw-accelerated and in-payload tags, no-op modify without VLAN, pop-eth and push-eth, invalid VID/protocol/missing attributes, ingress layout restoration, drop stats on helper errors, dump round-trips, and all offload mappings.
