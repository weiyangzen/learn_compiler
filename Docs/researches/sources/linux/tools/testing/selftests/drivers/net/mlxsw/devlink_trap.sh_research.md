# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap.sh

## Purpose
This mlxsw selftest checks generic devlink trap behavior during device deletion/reload. It repeatedly triggers the source-mac-is-multicast trap while reloading the driver to ensure ports and traps are dismantled safely under traffic.

## Important APIs and Data Structures
The topology uses two hosts and two switch ports bridged with VLAN filtering. The main test uses `devlink_trap_action_set`, `devlink_reload`, mausezahn packet generation, and forwarding harness setup/cleanup helpers.

## Control Flow
Setup creates a bridge over switch ports and initializes host interfaces. `dev_del_test()` starts continuous packets from H1 with a multicast source MAC, sets the `source_mac_is_multicast` trap action to `trap`, sleeps, reloads devlink, waits for netdevices to reappear, then rebuilds the test topology. It repeats this five times and kills the traffic generator.

## Dependencies
The test depends on mlxsw hardware, devlink reload support, devlink trap controls, mausezahn, four forwarding harness interfaces, bridge support, and the forwarding shell libraries.

## Integration Points
It exercises mlxsw trap delivery, port teardown, devlink reload, bridge membership, and the forwarding harness reinitialization path.

## Risks
The test is disruptive because it reloads the driver multiple times. It depends on fixed sleep after reload for netdevice recreation. If cleanup/setup fails mid-loop, trap cleanup and traffic generator termination are important to avoid leftover state.

## Test and Build Signals
Success is completing all reload iterations without errors while trapped traffic is active. The result is logged as `Device delete`, and the script exits with the forwarding harness status.
