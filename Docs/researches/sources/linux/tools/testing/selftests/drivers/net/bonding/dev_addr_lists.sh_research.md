# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/dev_addr_lists.sh

## Purpose
tests how bonding modes maintain multicast and device address lists, especially LACP multicast subscriptions during slave state changes.

## Important APIs/Data Structures
- Functions/classes: `destroy`, `cleanup`, `bond_cleanup_mode1`, `bond_cleanup_mode4`, `bond_listen_lacpdu_multicast`, `bond_listen_lacpdu_multicast_case_down`, `bond_listen_lacpdu_multicast_case_up`.
- Declared test cases: `bond_cleanup_mode1`, `bond_cleanup_mode4`, `bond_listen_lacpdu_multicast_case_down`, `bond_listen_lacpdu_multicast_case_up`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs destroy, cleanup, bond_cleanup_mode1, bond_cleanup_mode4, bond_listen_lacpdu_multicast, bond_listen_lacpdu_multicast_case_down, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `source "$lib_dir"/lag_lib.sh`
- `ip`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
