# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_ets.sh

## Purpose
This is the mlxsw offloaded datapath driver for the generic ETS scheduler selftest. It configures an ETS topology with a shaped bottleneck and devlink shared-buffer thresholds so DWRR, strict priority, and mixed scheduling can be observed through hardware counters.

## Important APIs/Data Structures
The file defines `ALL_TESTS` for ping, priomap, strict, mixed, and DWRR cases. `PARENT="parent 3:3"` tells the sourced ETS core where to attach child qdiscs. `switch_create` configures a root TBF on `swp2`, then calls `ets_switch_create`. `collect_stats` reads per-class bytes through `qdisc_parent_stats_get`.

## Control Flow
After sourcing `sch_ets_core.sh` and `devlink_lib.sh`, the script customizes switch setup, raises ingress pool admission, constrains selected egress TCs, and runs `ets_run`. Statistics collection waits for a counter update before returning bytes for requested streams.

## Dependencies
It depends on the forwarding ETS core, devlink pool threshold helpers, `tc`, qdisc JSON stats, and mlxsw hardware support for ETS/TBF offload. It calls `bail_on_lldpad` to avoid DCB userspace interference.

## Integration Points
The script is a callback provider for the shared ETS test harness. Its `switch_create` and `collect_stats` hooks plug hardware-specific setup into generic traffic-generation and validation logic.

## Risks
Buffer threshold tuning is hardware-sensitive. If counters update slowly or lldpad rewrites DCB state, DWRR observations can become noisy. The comments also note that VLAN ingress-qos-map is assumed to match the driver's hard-coded mapping.

## Test/Build Signals
The primary signals are successful ping, correct priomap behavior, and expected byte ratios from `collect_stats`. Setup failures in `tc` or devlink threshold writes fail the enclosing kselftest.
