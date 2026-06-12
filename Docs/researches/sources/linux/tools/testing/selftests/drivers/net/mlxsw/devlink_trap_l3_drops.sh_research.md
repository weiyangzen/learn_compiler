# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_drops.sh

## Purpose
Covers mlxsw devlink L3 drop traps by constructing routed IPv4/IPv6 failures and verifying that malformed or policy-dropped packets are counted by the correct trap.

## Important APIs and Data Structures
Exports tests for non-IP routing, multicast MAC with unicast DIP, loopback or multicast source/destination addresses, corrupted IP headers, multicast scope violations, blackhole routes and nexthops, and disabled ingress/egress RIFs. Helper payload builders `ipv4_payload_get` and `ipv6_payload_get` craft raw packet headers. `ping_check` validates that normal routed traffic is not trapped before each negative case.

## Control Flow
The script builds a two-host, two-router-port topology with IPv4 and IPv6 addressing and default routes. Each drop test sets the trap action, installs a tc egress filter on the expected forwarded path, injects matching bad traffic, and calls `devlink_trap_drop_test`. RIF-disabled tests temporarily move router ports under a bridge or remove RIF backing while traffic runs, then compare trap counters directly.

## Dependencies
Sources `lib.sh`, `tc_common.sh`, and `devlink_lib.sh`. It uses `ip route`, `ip nexthop`, `tc flower`, `$MZ`, devlink trap stat helpers, `forwarding_enable`, `vrf_prepare`, `__addr_add_del`, and route/neigh helpers.

## Integration Points
Connects L3 forwarding behavior to devlink drop accounting in the mlxsw datapath. It stresses route resolution, blackhole programming, RIF lifetime handling, and packet parser validation for both IPv4 and IPv6.

## Risks
Raw packet payloads embed checksums and addresses, so protocol changes or helper formatting changes can invalidate the stimuli. RIF disable tests rely on race windows while bridge/RIF objects are removed. Some filters use `skip_hw` intentionally, and confusing software/hardware counters could hide offload regressions.

## Test/Build Signals
Success is reported through per-case `log_test` messages and final `$EXIT_STATUS`. Important signals are increased trap counters, zero unexpected egress tc hits, and passing baseline pings. Requires four interfaces, mausezahn, tc, iproute2 nexthop support, and devlink trap support.
