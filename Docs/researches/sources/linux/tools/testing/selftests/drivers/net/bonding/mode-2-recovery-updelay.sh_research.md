# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/mode-2-recovery-updelay.sh

## Purpose
drives the shared LAG recovery test for bonding mode 2, focusing on recovery timing when `updelay` is configured.

## Important APIs/Data Structures
- Functions/classes: `cleanup`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs cleanup, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `source "$lib_dir"/lag_lib.sh`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
