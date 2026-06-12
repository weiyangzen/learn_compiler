# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/bond_ipsec_offload.sh

## Purpose
checks IPsec offload behavior across active-backup bonding by moving the active slave and verifying offloaded security association traffic remains correct.

## Important APIs/Data Structures
- Functions/classes: `active_slave_changed`, `test_offload`, `setup_env`, `setup_bond`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs active_slave_changed, test_offload, setup_env, setup_bond, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/lib.sh`
- `ip`
- `ping`
- `modprobe`
- `jq`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: timing waits may hide races or create flakes; cleanup traps must stay correct to avoid leaked namespaces/devices; JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
