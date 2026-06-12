# Research: sources/linux/tools/testing/selftests/net/forwarding/router_mpath_seed.sh

## Purpose
This test validates the multipath hash seed control exposed by the routing/nexthop stack. It checks seed set/get behavior, verifies that different seeds can move flows across nexthops, and ensures that unrelated route activity does not unexpectedly change a selected nexthop for a fixed seed.

## Important APIs/Data Structures
The script defines tests for IPv4/IPv6 pings, seed stability, seed get/set, and seed effect. It creates grouped nexthops 1000 and 2000 with ten members each, uses hardware stats where requested, and tracks counters through helper functions such as `nh_stats_snapshot`, `get_active_nh`, `probe_nh`, and `probe_seed`.

## Control Flow
Setup creates two hosts, two routers, and grouped nexthops. `test_mpath_seed_get` writes and reads the seed. The seed tests send mausezahn traffic for a flow, observe the active nexthop, change seeds, and verify coverage or stability properties. Cleanup deletes groups and all member nexthops.

## Dependencies
It sources `lib.sh` and depends on `ip nexthop`, multipath seed control, mausezahn, VRF helpers, and nexthop/link counter helpers. IPv4 and IPv6 forwarding are both required.

## Integration Points
The test integrates routing hash seed configuration with nexthop group selection and traffic counters. It is useful for validating deterministic ECMP hashing and for catching regressions in global or per-netns multipath seed handling.

## Risks
Hash outcomes are sensitive to selected packet fields and kernel hashing changes. Statistics collection may be delayed in hardware paths. The stability checks assume that seed-only changes are the intended cause of nexthop movement.

## Test/Build Signals
Signals include ping success, seed read/write equality, active-nexthop movement/coverage checks, and `log_test` output for each seed case. There is no build step.
