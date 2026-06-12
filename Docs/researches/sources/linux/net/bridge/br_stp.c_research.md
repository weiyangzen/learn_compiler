# Research: sources/linux/net/bridge/br_stp.c

## Purpose

`br_stp.c` implements the generic kernel Spanning Tree Protocol state machine for Linux bridges. It handles port state transitions, root bridge/root port selection, designated port selection, configuration BPDU effects, topology-change detection, STP timer parameter setters, and ageing-time adjustments during topology changes.

## Important APIs/Data Structures

Exported bridge-internal APIs include `br_set_state()`, `br_port_get_stp_state()`, `br_get_port()`, `br_become_root_bridge()`, `br_transmit_config()`, `br_transmit_tcn()`, `br_topology_change_detection()`, `br_config_bpdu_generation()`, `br_configuration_update()`, `br_become_designated_port()`, `br_port_state_selection()`, `br_received_config_bpdu()`, `br_received_tcn_bpdu()`, `br_set_hello_time()`, `br_set_max_age()`, `__set_ageing_time()`, `br_set_ageing_time()`, `br_get_ageing_time()`, `__br_set_topology_change()`, `__br_set_forward_delay()`, and `br_set_forward_delay()`.

The file works primarily on `struct net_bridge`, `struct net_bridge_port`, `struct br_config_bpdu`, bridge IDs, port IDs, timers, and `struct switchdev_attr`. It maintains STP extended stats for BPDU and transition counters.

## Control Flow

Port state changes go through `br_set_state()`, which skips MRP-aware ports, updates `p->state`, optionally propagates MST state, asks switchdev to offload the STP state, logs the transition, and updates STP transition counters under kernel STP. Root selection compares each eligible port's advertised root, cost, designated bridge, designated port, and local port ID; root-blocked ports are forced through a listening state rather than becoming the root port. Designated port selection updates local ports that should advertise bridge information.

When the bridge becomes root, `br_become_root_bridge()` restores bridge timer values, detects topology change, cancels TCN retransmission, generates config BPDUs, and starts the hello timer if the bridge device is up. `br_transmit_config()` rate-limits configuration BPDUs with the per-port hold timer and computes message age from the current root port when not root. Received config BPDUs are compared by `br_supersedes_port_info()`, recorded into port state when superior, then trigger configuration and port-state recomputation. TCN BPDUs from designated ports cause topology-change detection and an acknowledgement config BPDU.

Timer setters convert userspace clock ticks to jiffies and enforce 802.1D bounds when STP is active. Ageing-time updates are offloaded to switchdev when possible and reschedule FDB garbage collection. Topology-change state temporarily reduces ageing time to twice forward delay under kernel STP, then restores bridge ageing time when the change expires.

## Dependencies

The file depends on `br_private.h`, `br_private_stp.h`, RCU list helpers, switchdev, timers, FDB cleanup, multicast port enablement, MST helpers, and netlink notifications. It expects many functions to be called under `br->lock`, as documented by comments. It also exports `br_port_get_stp_state()` and `br_get_ageing_time()` for other kernel users.

## Integration Points

`br_stp_if.c` calls this file when ports and bridges are enabled/disabled or when priorities and costs change. `br_stp_bpdu.c` calls `br_received_config_bpdu()` and `br_received_tcn_bpdu()` after parsing BPDUs, and this file calls back into BPDU send helpers. `br_stp_timer.c` invokes configuration generation, topology-change expiration, and TCN retransmission. Netlink and sysfs call the timer/priority/cost setters. Switchdev receives STP state and ageing-time attributes.

## Risks

The STP state machine is lock-sensitive and assumes bridge-port lists and STP fields are protected by `br->lock`. Incorrect timer or BPDU message-age handling can cause unstable root selection or loops. Switchdev offload failures are partly warning-only for STP state but hard errors for ageing-time setters, so behavior can differ by hardware. MRP-aware ports are skipped in `br_set_state()`, which is necessary for MRP coexistence but can surprise callers expecting a state write.

## Test/Build Signals

Runtime tests should enable kernel STP, attach multiple ports, change bridge priority, port priority, path cost, hello/max-age/forward-delay, and observe root/designated transitions. BPDU interoperability tests should verify superior BPDU adoption, designated-port replies, TCN propagation, topology-change ageing-time reduction, and root-block behavior. Build/test coverage should include MST and switchdev enabled, and should verify `br_port_get_stp_state()` and `br_get_ageing_time()` exports are available to modules.

