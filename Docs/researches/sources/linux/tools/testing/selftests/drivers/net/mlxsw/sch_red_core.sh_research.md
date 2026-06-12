# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_red_core.sh

## Purpose
This file provides the common topology and validation routines for mlxsw RED tests. It validates ECN marking, RED dropping, no-drop mode, multicast backlog accounting, and qevent mirroring/trapping for RED qdiscs in offloaded paths.

## Important APIs/Data Structures
The topology uses eight netifs, host helpers `h1_create`, `h2_create`, and `h3_create`, and switch setup with routed and bridged paths. Core data functions include `get_tc`, `get_qdisc_handle`, `get_qdisc_backlog`, `get_nmarked`, `get_qdisc_npackets`, and packet generation through `$MZ`.

## Control Flow
`setup_prepare` establishes hosts, switch ports, VRFs, routes, qdiscs, and addresses. Test helpers build backlog with controlled traffic, read qdisc and port counters, and assert marking or dropping around configured thresholds. Specialized wrappers install qevent mirror or trap rules, then compare event counters.

## Dependencies
It sources forwarding `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`. Runtime dependencies include `tc`, devlink, mausezahn, bridge/VRF setup, JSON qdisc stats, and mlxsw counter support.

## Integration Points
`sch_red_ets.sh`, `sch_red_prio.sh`, and `sch_red_root.sh` source this file and provide qdisc installation functions. The core expects those wrappers to call `do_ecn_test`, `do_red_test`, and qevent helpers with appropriate backlog values.

## Risks
The tests rely on timing, backlog stabilization, and exact counter increments. Background traffic or counter update latency can cause false negatives. Hardware differences in queue mapping or qevent support can change expected counters.

## Test/Build Signals
Signals are ping success, expected ECN mark counters, RED packet/drop counters, backlog cleanup, multicast queue backlog, and qevent mirror/trap counter changes.
