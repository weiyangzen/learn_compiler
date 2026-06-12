# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_policer.sh

## Purpose
Validates devlink trap policer configuration and enforcement for mlxsw L3 drop traps, using the blackhole route trap as controlled traffic source.

## Important APIs and Data Structures
Important functions include `rate_limits_test`, `burst_limits_test`, `trap_rate_get`, `policer_drop_rate_get`, `__rate_test`, and `__burst_test`. The topology uses two routed hosts with jumbo MTUs and a blackhole IPv4 route. The script binds policers to the `l3_drops` trap group and queries policer IDs with `devlink -j -p trap policer show | jq`.

## Control Flow
Setup reloads devlink state, prepares VRFs, creates hosts/router ports, adds a blackhole route, and sets `blackhole_route` action to trap. Limit tests attempt invalid and boundary rate/burst values. Rate tests send unrestricted and paced traffic, comparing measured trap receive rate and policer drop rate. Burst tests send fixed packet counts and compare trap and policer counters before and after.

## Dependencies
Sources forwarding `tc_common.sh`, `lib.sh`, and `devlink_lib.sh`. Depends on `devlink trap policer`, `devlink trap group`, `jq`, mausezahn traffic helpers (`start_traffic`/`stop_traffic`), deferred cleanup helpers, and `bc`-style arithmetic from shell.

## Integration Points
Exercises the devlink policer API, mlxsw policer hardware limits, group-to-policer binding, and trap counter accounting. It is a direct integration test between devlink userspace knobs and hardware CPU policing.

## Risks
Rate checks use ten-second windows and a +/-10% tolerance, so busy systems or weak traffic generation can be flaky. The script assumes policer 1, middle, and last policer exist and behave uniformly. Incorrect cleanup could leave trap groups bound to policers, so reload/defer use is important.

## Test/Build Signals
Pass signals are rejected invalid limits, accepted min/max limits, measured trap rate near 1000 pps, nonzero drops when over limit, and zero drops when paced or unbound. Requires four interfaces, devlink trap policers, jq, and stable traffic generation.
