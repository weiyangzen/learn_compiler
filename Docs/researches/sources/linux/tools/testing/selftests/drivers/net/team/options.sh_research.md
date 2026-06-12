# Research: sources/linux/tools/testing/selftests/drivers/net/team/options.sh

## Purpose
Exercises the Linux team driver's netlink option surface by creating a team device and dummy member, then proving that supported global and per-port options can be set and read back with `teamnl`.

## Important APIs/Data Structures
`teamnl getoption/setoption`, `ip link ... type team`, `ip link ... type dummy`, `check_err`, `check_fail`, `log_test`, and `tests_run`; data is mostly option names, boolean/string/integer option values, and the optional `--port=<ifname>` selector.

## Control Flow
The script reruns itself inside a private network namespace, creates `dummy0` and `team0`, then runs `ALL_TESTS`. Helper functions attach a port if needed, construct the `teamnl` port flag, set an option, read it back, and record kselftest status. The main option matrix checks bad option lookup, mode selection, notification and multicast counters, and per-port enable/link/priority/queue settings. Separate tests verify that `enabled` synchronizes `rx_enabled` and `tx_enabled`, and that changing one direction clears aggregate `enabled`.

## Dependencies
Requires root or kselftest namespace privileges, kernel team driver support, `teamnl`, `iproute2`, and `tools/testing/selftests/net/lib.sh`.

## Integration Points
Runs as a kselftest program in the team driver selftest group and uses shared net test result accounting from `net/lib.sh`; it targets the kernel team's generic netlink option implementation.

## Risks
Failures can come from missing `teamnl`, unavailable team module support, stale option names, or implicit option semantics changing. Missing detach cleanup after an early command failure could affect later subtests in the same namespace.

## Test/Build Signals
Build is shell-only. Passing output is driven by `log_test` entries and zero `EXIT_STATUS`; command errors and mismatched option values set failures through the net selftest helpers.
