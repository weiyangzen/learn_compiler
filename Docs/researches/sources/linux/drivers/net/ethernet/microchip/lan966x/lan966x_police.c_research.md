# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_police.c

## Purpose
This file implements ingress port policer offload for LAN966x TC matchall/flower actions.

## Important APIs/Data Structures
`struct lan966x_tc_policer` stores rate in kilobits per second and burst in bytes before conversion. Exported APIs are `lan966x_police_port_add`, `lan966x_police_port_del`, and `lan966x_police_port_stats`. Per-port state stores `police_id` and baseline `flow_stats`.

## Control Flow
Add validates action semantics: exceed must drop, conform must pipe or accept, accept must be last, peak/average/overhead and packet-rate policing are unsupported, only ingress is allowed, shared ingress blocks are rejected, and only one policer per port is allowed. It converts byte rate to kbps, then hardware rate/burst units, programs ANA policer mode/state/config, enables the port policer and order, stores the ID, and captures baseline stats. Delete validates the ID, resets policer registers, disables the port policer, and clears state. Stats return deltas from current netdev RX counters.

## Dependencies
It depends on flow action structures, netlink extack, LAN966x stats, ANA policer registers, and per-port TC state from `lan966x_main.h`.

## Integration Points
TC action offload paths call these functions for add/delete/stats. `lan966x_stats_get` supplies counter deltas for hardware stats reporting.

## Risks
Only port-level ingress policing is supported; shared blocks and egress rules are rejected. Hardware rate and burst field limits can reject large configurations. Stats are derived from aggregate port counters rather than dedicated policer counters, so they approximate action deltas from the add/stats baseline.

## Test/Build Signals
Runtime validation includes TC police rules with supported drop/pipe or drop/ok actions, extack messages for unsupported action forms, hardware rate limiting, delete by matching ID, and immediate stats updates showing RX packet/byte/drop deltas.
