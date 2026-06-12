# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/bond-arp-interval-causes-panic.sh

## Purpose
reproduces a bonding teardown scenario involving `arp_interval` and ns targets to guard against kernel panics when a monitored bond is removed.

## Important APIs/Data Structures
- Functions/classes: `finish`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs finish, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `ip`
- `ping`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
