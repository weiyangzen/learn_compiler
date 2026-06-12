# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ethtool_extended_state.sh

## Purpose
tests ethtool link extended-state reporting for autonegotiation, forced mode, and no-cable conditions.

## Important APIs/Data Structures
- Functions/classes: `setup_prepare`, `ethtool_ext_state`, `autoneg`, `autoneg_force_mode`, `no_cable`.
- Declared test cases: `autoneg`, `autoneg_force_mode`, `no_cable`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs setup_prepare, ethtool_ext_state, autoneg, autoneg_force_mode, no_cable, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `source ethtool_lib.sh`
- `ip`
- `ethtool`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
