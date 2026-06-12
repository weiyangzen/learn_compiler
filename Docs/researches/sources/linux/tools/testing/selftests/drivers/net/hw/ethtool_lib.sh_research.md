# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ethtool_lib.sh

## Purpose
is a shell helper library for ethtool link-mode tests, parsing speeds, common capabilities, and advertisement masks.

## Important APIs/Data Structures
- Functions/classes: `speeds_arr_get`, `ethtool_set`, `dev_linkmodes_params_get`, `dev_speeds_get`, `common_speeds_get`, `different_speeds_get`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs speeds_arr_get, ethtool_set, dev_linkmodes_params_get, dev_speeds_get, common_speeds_get, different_speeds_get, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `ip`
- `ethtool`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
