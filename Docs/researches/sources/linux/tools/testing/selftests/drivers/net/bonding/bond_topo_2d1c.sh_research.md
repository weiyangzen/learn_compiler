# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/bond_topo_2d1c.sh

## Purpose
provides a reusable two-device, one-client bonding topology with server, gateway, and client namespaces plus connectivity checks.

## Important APIs/Data Structures
- Functions/classes: `gateway_create`, `gateway_destroy`, `server_create`, `bond_reset`, `server_destroy`, `client_create`, `client_destroy`, `setup_prepare`, `cleanup`, `bond_check_connection`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs gateway_create, gateway_destroy, server_create, bond_reset, server_destroy, client_create, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `ip`
- `tc`
- `ping`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: timing waits may hide races or create flakes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
