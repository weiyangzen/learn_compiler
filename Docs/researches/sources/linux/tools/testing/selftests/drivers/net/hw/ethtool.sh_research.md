# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ethtool.sh

## Purpose
tests ethtool link mode negotiation by forcing speed advertisements across paired hosts and checking that negotiated speeds match common capability rules.

## Important APIs/Data Structures
- Functions/classes: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `setup_prepare`, `cleanup`, `same_speeds_autoneg_off`, `different_speeds_autoneg_off`, `combination_of_neg_on_and_off`, `hex_speed_value_get`, `subset_of_common_speeds_get`, `speed_to_advertise_get`.
- Declared test cases: `same_speeds_autoneg_off`, `different_speeds_autoneg_off`, `combination_of_neg_on_and_off`, `advertise_subset_of_speeds`, `check_highest_speed_is_chosen`, `different_speeds_autoneg_on`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs h1_create, h1_destroy, h2_create, h2_destroy, setup_prepare, cleanup, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `source ethtool_lib.sh`
- `ethtool`
- `ping`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
