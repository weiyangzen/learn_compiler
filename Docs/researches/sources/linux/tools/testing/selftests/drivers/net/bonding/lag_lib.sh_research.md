# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/lag_lib.sh

## Purpose
is the shared LAG helper library for bonding recovery tests, creating paired namespaces, veth links, bonds, and recovery assertions.

## Important APIs/Data Structures
- Functions/classes: `test_LAG_cleanup`, `lag_setup2x2`, `lag_cleanup`, `lag_setup_network`, `lag_reset_network`, `create_bond`, `test_bond_recovery`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs test_LAG_cleanup, lag_setup2x2, lag_cleanup, lag_setup_network, lag_reset_network, create_bond, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `ip`
- `ping`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: timing waits may hide races or create flakes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
