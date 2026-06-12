# Research: sources/linux/net/sched/act_skbedit.c

## Purpose
`act_skbedit.c` implements tc metadata editing for skbs. It can set priority, inherit priority from IP DS field, choose transmit or receive queue mapping, set mark bits with a mask, and set packet type.

## Important APIs/Data Structures
The action is registered as `act_skbedit_ops`, kind `skbedit`, ID `TCA_ID_SKBEDIT`. Configuration is held in RCU-managed `struct tcf_skbedit_params`, including flags, priority, queue mapping, mapping range, mark, mask, packet type, and control action.

Important functions include `tcf_skbedit_hash()`, `tcf_skbedit_act()`, `tcf_skbedit_init()`, `tcf_skbedit_dump()`, `tcf_skbedit_get_fill_size()`, and `tcf_skbedit_offload_act_setup()`.

## Control Flow
Initialization parses optional edit attributes, validates packet type and queue-mapping restrictions, handles pure flags such as `SKBEDIT_F_TXQ_SKBHASH` and `SKBEDIT_F_INHERITDSFIELD`, creates or replaces the action, validates the control action, allocates parameters, fills defaults such as all-bits mark mask, and RCU-swaps the parameter block.

At runtime, `tcf_skbedit_act()` updates stats and applies configured edits. Priority can be set directly or inherited from IPv4/IPv6 DSCP after pulling enough network header. Queue mapping may use an skb hash modulo a configured range and caps through `netdev_cap_txqueue()`. Mark updates clear masked bits and OR in masked configured bits. Packet type is assigned directly. Header pull failure drops the packet.

## Dependencies
This file depends on skb metadata fields, IP and IPv6 DS field helpers, tx queue mapping APIs, tc action core, netlink parsing, RCU, and flow action offload definitions.

## Integration Points
Netlink exposes `TCA_SKBEDIT_*` attributes. Offload maps supported single-option modes to `FLOW_ACTION_MARK`, `FLOW_ACTION_PTYPE`, `FLOW_ACTION_PRIORITY`, or `FLOW_ACTION_RX_QUEUE_MAPPING`; transmit queue mapping and inherit-dsfield are rejected for offload. On egress queue changes, it calls `netdev_xmit_skip_txqueue(true)` when `CONFIG_NET_EGRESS` is enabled.

## Risks
Multiple flags can be configured, but offload setup supports only selected shapes. Receive-side queue mapping is hardware-only unless `skip_sw` is requested. DS field inheritance depends on packet protocol and sufficient header data. Mark masking behavior can surprise callers because unspecified mask defaults to all bits only after parameter construction. Queue range validation must prevent wraparound.

## Test/Build Signals
Build signals include module compilation and fill-size/offload hooks. Runtime tests should cover each edit flag, queue hash range selection, ingress queue mapping rejection without `skip_sw`, DSCP inheritance for IPv4 and IPv6, short-header drop behavior, mark mask behavior, packet type validation, dump round-trip, and offload mapping/rejection.
