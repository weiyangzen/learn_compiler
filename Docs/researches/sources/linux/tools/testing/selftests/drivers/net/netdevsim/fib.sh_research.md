# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/fib.sh

## Purpose
This test validates the FIB offload notification API using netdevsim as a listener. It covers IPv4 and IPv6 route add/delete/replace, metrics, TOS/prefix length, replay after devlink reload, multipath behavior, flushes, and error paths under resource pressure or delete failure injection.

## Important APIs/data structures
Important constants are `DEV_ADDR=1337`, `DEV`, `DEBUGFS_DIR`, and `DEVLINK_DEV`. Most detailed route cases are delegated to `fib_offload_lib.sh` helper functions. Local wrappers bind those helpers to namespace `testns1`.

## Control flow
`setup_prepare` loads netdevsim, creates one simulated port, creates `testns1`, and reloads the devlink instance into that namespace. Before running, `fib_notify_on_flag_change_set 1` enables IPv4/IPv6 notifications, and after the first run it sets the sysctls to `0` and repeats all tests. Error-path tests reduce devlink FIB resource sizes or write debugfs failure toggles.

## Dependencies
The script sources forwarding `lib.sh`, `fib_offload_lib.sh`, and `devlink_lib.sh`. It requires `ip`, `devlink`, `jq`, netns support, netdevsim sysfs/debugfs, and route offload support in the kernel under test.

## Integration points
The main integration is between kernel FIB notifier/offload behavior, devlink resource accounting, namespace reload, and netdevsim debugfs failure injection.

## Risks
Because many assertions live in sourced libraries, this file's local logic depends on those helper contracts. Resource-size tests intentionally trigger failed offloads and rely on cleanup restoring resource limits.

## Test/build signals
Each wrapper logs via helper or local `log_test`. The full suite runs twice under different `fib_notify_on_flag_change` sysctl settings and exits with `EXIT_STATUS`.
