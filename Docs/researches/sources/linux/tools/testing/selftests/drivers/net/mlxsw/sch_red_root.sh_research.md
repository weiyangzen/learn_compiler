# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_red_root.sh

## Purpose
This wrapper runs the RED core tests with a single RED qdisc attached directly under the root TBF parent. It validates root-level RED/ECN behavior without a multiband scheduler.

## Important APIs/Data Structures
`ALL_TESTS` covers ping, ECN, per-band ECN, no-drop, RED drop, multicast backlog, and RED qevent mirror. `BACKLOG=300000` is the RED threshold target. `install_qdisc` creates a RED qdisc at handle `108:` under `parent 1:`.

## Control Flow
Each test installs a root RED qdisc with optional `ecn`, `nodrop`, or `qevent` arguments, defers removal, and invokes the corresponding common routine from `sch_red_core.sh` for traffic class `10`.

## Dependencies
It sources `sch_red_core.sh` and depends on the core topology, qdisc counter helpers, mausezahn traffic, and `bail_on_lldpad`.

## Integration Points
This file is the root-qdisc variant in the RED test family. It isolates behavior that could otherwise be hidden by ETS or PRIO child band mapping.

## Risks
Single-threshold tests are less able to catch band leakage, but more sensitive to root parent configuration. Counter update latency can still affect backlog and marking checks.

## Test/Build Signals
Signals are successful setup, expected ECN marks, RED drops, no-drop behavior, multicast backlog observation, and qevent mirror counter increments.
