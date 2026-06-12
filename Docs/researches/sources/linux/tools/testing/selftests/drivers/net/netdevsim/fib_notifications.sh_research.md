# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/fib_notifications.sh

## Purpose
This script verifies route monitor notifications emitted when FIB offload or trap flags change for IPv4 and IPv6 routes. It specifically tests notification counts and `rt_trap` or `rt_offload_failed` flags under different `fib_notify_on_flag_change` sysctl values.

## Important APIs/data structures
Key helpers are `check_rt_offload_failed`, `check_rt_trap`, `route_notify_check`, `route_addition_check`, `route_deletion_check`, and `route_replacement_check`. It uses `$IP` as `ip -n testns1`, `DEBUGFS_DIR/fib/fail_route_offload`, and temporary files for `ip monitor route` output.

## Control flow
Setup creates a netdevsim device, reloads it into `testns1`, and creates `dummy1`. Test cases run additions, deletions, replacements, and forced offload failures for IPv4 and IPv6. For add/replace, sysctl values `0`, `1`, and `2` drive expected notification counts. Monitor output is killed after the route operation and parsed.

## Dependencies
It depends on `ip monitor route`, netns support, netdevsim FIB debugfs knobs, `devlink`, shell job control via `kill_process`, and forwarding `lib.sh`.

## Integration points
The file links kernel route notifier semantics to observable rtnetlink monitor output, with netdevsim simulating trap/offload-failed state changes.

## Risks
The test uses sleeps around monitor startup and route operations, making it timing-sensitive on very slow systems. Temporary monitor output parsing assumes the first two lines correspond to the tested route event sequence.

## Test/build signals
Each scenario logs a named kselftest result. Wrong line counts, missing flags, or unexpected command success/failure set `RET` and affect `EXIT_STATUS`.
