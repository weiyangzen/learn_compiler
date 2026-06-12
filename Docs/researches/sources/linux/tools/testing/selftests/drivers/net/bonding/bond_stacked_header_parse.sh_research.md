# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/bond_stacked_header_parse.sh

## Purpose
verifies that bond transmit path parsing handles stacked headers such as VLAN encapsulation when choosing slaves or hashing traffic.

## Important APIs/Data Structures
- Functions/classes: `bond_test_stacked_header_parse`.
- Declared test cases: `bond_test_stacked_header_parse`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs bond_test_stacked_header_parse, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `ip`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: timing waits may hide races or create flakes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
