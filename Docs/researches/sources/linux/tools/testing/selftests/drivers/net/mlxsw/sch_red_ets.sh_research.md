# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_red_ets.sh

## Purpose
This wrapper runs the RED core tests with RED qdiscs attached under an ETS scheduler. It checks whether per-band RED behavior is isolated correctly across two traffic classes.

## Important APIs/Data Structures
`ALL_TESTS` includes ping, ECN, per-band ECN, ECN no-drop, RED drop, multicast backlog, qevent mirror/trap, and ECN mirror tests. `QDISC` defaults to `ets`, while `BACKLOG1` and `BACKLOG2` give separated RED thresholds for two bands. Install helpers create an ETS root at handle `10:` and RED qdiscs at `108:` and `107:`.

## Control Flow
Each test installs the ETS root and two RED children with optional `ecn`, `nodrop`, or `qevent` arguments, defers uninstall, and then calls the matching `sch_red_core.sh` routine for both bands.

## Dependencies
It sources `sch_red_core.sh` and depends on that file's topology, packet generation, counter helpers, and cleanup. It also calls `bail_on_lldpad` before setup.

## Integration Points
The file acts as a scheduler-specific binding for common RED validation. `sch_red_prio.sh` reuses it by changing `QDISC` to `prio` before sourcing.

## Risks
The thresholds are deliberately far apart; if queue selection or priority mapping changes, tests may appear to leak between bands. Failure to remove both child qdiscs can leave state for later tests.

## Test/Build Signals
Each wrapper test logs through the RED core. Specific signals are correct marking around each backlog, no stale backlog on non-busy ETS, and qevent counter changes for early drops or marks.
