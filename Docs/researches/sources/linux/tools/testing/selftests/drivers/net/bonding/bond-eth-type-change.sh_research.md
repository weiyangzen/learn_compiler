# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/bond-eth-type-change.sh

## Purpose
tests how bond enslaving handles lower devices whose Ethernet type changes, covering allowed and rejected type transitions.

## Important APIs/Data Structures
- Functions/classes: `bond_check_flags`, `bond_test_enslave_type_change`, `bond_test_unsuccessful_enslave_type_change`, `bond_test_successful_enslave_type_change`.
- Declared test cases: `bond_test_unsuccessful_enslave_type_change`, `bond_test_successful_enslave_type_change`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs bond_check_flags, bond_test_enslave_type_change, bond_test_unsuccessful_enslave_type_change, bond_test_successful_enslave_type_change, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `ip`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
