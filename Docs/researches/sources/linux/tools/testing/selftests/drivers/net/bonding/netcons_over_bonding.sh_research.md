# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/netcons_over_bonding.sh

## Purpose
validates netconsole operation over a bonded interface, including enabling netpoll, target reenablement after bond deletion, and message delivery through the bond.

## Important APIs/Data Structures
- Functions/classes: `setup_bonding_ifaces`, `create_ifaces_bond`, `link_ifaces_bond`, `create_all_ifaces`, `configure_ifaces_ips`, `test_enable_netpoll_on_enslaved_iface`, `test_delete_bond_and_reenable_target`, `test_send_netcons_msg_through_bond_iface`, `enable_netcons_ns`.

## Control Flow
Creates isolated namespaces and bonded veth topology, configures addresses and netconsole target state, runs targeted netpoll/netconsole scenarios, then removes namespaces and restores netconsole state through traps.

## Dependencies
- `source "${SCRIPTDIR}"/../lib/sh/lib_netcons.sh`
- `ip`
- `modprobe`
- `netconsole`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness.
