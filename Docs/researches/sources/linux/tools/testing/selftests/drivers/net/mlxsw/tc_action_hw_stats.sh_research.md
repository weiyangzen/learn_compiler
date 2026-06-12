# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/tc_action_hw_stats.sh

## Purpose
This selftest verifies mlxsw support for tc action `hw_stats` modes and the corresponding flow counter resource accounting.

## Important APIs/Data Structures
`ALL_TESTS` covers default, immediate, delayed, and disabled hardware stats. `hw_stats_test(name, action_hw_stats, occ_delta, expected_packet_count)` is the shared validator.

## Control Flow
Setup initializes a host and switch port with clsact. For supported modes, the script records flow counter occupancy, adds a flower drop rule with the requested `hw_stats` setting, checks occupancy delta, sends one packet, verifies packet count, deletes the rule, and logs. The delayed mode is expected to fail insertion.

## Dependencies
It sources `tc_common.sh`, `lib.sh`, and `devlink_lib.sh`, and calls `check_tc_action_hw_stats_support`. It uses mausezahn, tc packet counters, and devlink `counters flow` occupancy.

## Integration Points
The test joins tc action options with devlink resource accounting, making sure user-visible `hw_stats` selection maps to mlxsw counter allocation.

## Risks
Counter occupancy must be stable around the rule insertion. Hardware or kernel support for delayed stats changes would require expectation updates.

## Test/Build Signals
Signals are expected occupancy deltas, packet count matches for enabled stats, zero count for disabled stats, and rejected delayed mode.
