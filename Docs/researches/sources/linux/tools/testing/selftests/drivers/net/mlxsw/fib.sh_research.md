# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/fib.sh

## Purpose
Runs generic FIB offload API tests with the mlxsw device moved into a network namespace, covering route add/replace/delete/replay behavior for IPv4 and IPv6.

## Important APIs and Data Structures
Most test functions are wrappers around `fib_offload_lib.sh` APIs such as `fib_ipv4_metric_test` and `fib_ipv6_replay_multipath_test`. Local replacements `ipv4_local_replace` and `ipv6_local_replace` use dummy interfaces and `fib4_trap_check`/`fib6_trap_check`. `fib_notify_on_flag_change_set` toggles IPv4/IPv6 sysctls.

## Control Flow
`setup_prepare` creates `testns1` and reloads the devlink device into it. Tests run once with `fib_notify_on_flag_change=1` and again with it set to 0. Cleanup reloads the device back to the current namespace and deletes the namespace.

## Dependencies
Sources `lib.sh`, `devlink_lib.sh`, and `fib_offload_lib.sh`; uses `ip netns`, `devlink dev reload`, route commands, and sysctl inside the namespace.

## Integration Points
Integrates mlxsw with the kernel FIB offload notification path and generic forwarding selftest FIB scenarios.

## Risks
Moving the devlink device between namespaces is disruptive and must be restored. Route replay tests depend on devlink reload behavior. Local/main table replacement semantics are subtle and version-dependent.

## Test/Build Signals
Signals are route `trap`/`offload` flag checks from fib_offload_lib and successful namespace reloads. `NUM_NETIFS=0`; the test uses the devlink device rather than veth topology.
