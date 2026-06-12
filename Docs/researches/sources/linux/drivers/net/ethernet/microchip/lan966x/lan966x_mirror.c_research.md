# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_mirror.c

## Purpose
This file implements TC matchall mirred mirror offload for LAN966x ingress and egress ports.

## Important APIs/Data Structures
The exported functions are `lan966x_mirror_port_add`, `lan966x_mirror_port_del`, and `lan966x_mirror_port_stats`. Driver state uses `lan966x->mirror_monitor`, `mirror_mask[ingress]`, `mirror_count`, and per-port TC mirror IDs/stats.

## Control Flow
Add validates that the destination is a LAN966x port, prevents duplicate mirrors on the same source/direction, enforces a single monitor port while mirroring is active, rejects self-mirroring, updates the source mask, writes the monitor port register, and enables ingress or egress mirroring. Delete clears the source bit, disables the relevant hardware path, and clears the monitor when no mirrors remain. Stats report deltas from per-port RX or TX counters.

## Dependencies
It depends on flow action entries, netdev validation, LAN966x stats aggregation, and ANA mirror registers.

## Integration Points
TC matchall handling calls these functions for mirror add/delete/stats. The monitor destination is another LAN966x netdev. Shared stats are supplied by `lan966x_stats_get`.

## Risks
Only one monitor port can be active across all mirror rules. Ingress and egress masks are indexed by a bool, so callers must pass consistent direction values. Egress programming writes `ANA_EMIRRORPORTS` from `mirror_mask[0]`, which should be reviewed against the intended ingress/egress index mapping.

## Test/Build Signals
Runtime validation includes TC mirror rules to a LAN966x port, rejection of external/self destinations, one-monitor enforcement, ingress and egress packet copies, and immediate hardware stats deltas.
