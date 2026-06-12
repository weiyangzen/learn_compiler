# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_switchdev.h

## Purpose
`icssg_switchdev.h` declares the switchdev notifier registration interface and the ICSSG netdev eligibility predicate used between the main PRUETH driver and switchdev implementation.

## Important APIs and Data Structures
The header declares `prueth_switchdev_register_notifiers(struct prueth *prueth)`, `prueth_switchdev_unregister_notifiers(struct prueth *prueth)`, and `prueth_dev_check(const struct net_device *ndev)`. It includes `icssg_prueth.h` for `struct prueth` and netdev-related driver state.

## Control Flow
There is no executable control flow. The registration functions are implemented in `icssg_switchdev.c`, while `prueth_dev_check()` is implemented in `icssg_prueth.c` and used as the switchdev object/attribute filter.

## Dependencies
The header depends on `icssg_prueth.h`, which brings in the driver-private definitions and kernel networking dependencies needed for prototypes.

## Integration Points
`icssg_prueth.c` includes this header to register/unregister switchdev notifiers and to pass notifier blocks into `switchdev_bridge_port_offload()`. `icssg_switchdev.c` includes it to expose its registration functions and call `prueth_dev_check()`.

## Risks
Because `prueth_dev_check()` is declared here but implemented in the main non-SR1 driver, this header is tied to the non-SR1 switch-capable build path. Any change to the predicate semantics can broaden or narrow which netdevs receive bridge object programming.

## Test and Build Signals
Build validation is simple: both `icssg_prueth.c` and `icssg_switchdev.c` must agree on prototypes. Runtime validation is notifier registration during probe, notifier unregistration during remove, and bridge operations affecting only running ICSSG switch-mode ports.
