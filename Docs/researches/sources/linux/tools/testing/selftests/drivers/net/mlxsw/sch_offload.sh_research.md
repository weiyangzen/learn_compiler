# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sch_offload.sh

## Purpose
This selftest verifies qdisc offload indication for mlxsw-supported scheduler compositions. It distinguishes valid offloaded qdisc trees from unsupported combinations that must remain non-offloaded.

## Important APIs/Data Structures
`ALL_TESTS` covers root qdiscs, root TBF with child qdiscs, ETS/PRIO trees, and ETS/PRIO under port TBF. Helper constructors `with_ets`, `with_prio`, `with_red`, `with_tbf`, `with_pfifo`, `with_bfifo`, and `with_drr` create qdiscs around a callback. `check_all_offloaded` and `check_not_offloaded` query qdisc stats.

## Control Flow
`with_qdiscs` recursively builds a qdisc tree from a token list. `do_test_combinations` enumerates supported container, leaf, and FIFO combinations, then enumerates known unsupported double-leaf or DRR cases. Each public test selects a root or parent context and logs offloaded or not-offloaded expectations.

## Dependencies
It depends on `lib.sh`, `tc`, qdisc stat helpers, and a single mlxsw netdev from `NETIFS[p1]`.

## Integration Points
The script integrates with tc qdisc offload reporting by checking `.offloaded` from qdisc stats and by parsing `tc qdisc show ... invisible` for any non-offloaded qdisc.

## Risks
The recursive construction assumes every qdisc can be deleted cleanly after callback execution. Parsing `tc` textual output for unoffloaded parents is brittle if output changes. Unsupported combinations must match current mlxsw driver policy.

## Test/Build Signals
Each generated qdisc composition logs a specific result. Failures are missing qdisc handles, unexpected offload flags, or unsupported qdiscs marked as offloaded.
