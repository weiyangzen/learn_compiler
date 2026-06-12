# Research: sources/linux/net/dsa/conduit.h

## Purpose
This header declares the conduit-management functions used by the DSA core and related netdevice paths.

## Important APIs and Data Structures
It forward-declares `struct dsa_port`, `struct net_device`, `struct netdev_lag_upper_info`, and `struct netlink_ext_ack`. It declares setup/teardown APIs for physical conduits and LAG conduits, plus `__dsa_conduit_hwtstamp_validate()`.

## Control Flow
There is no executable control flow. The declarations connect `dsa.c`, `conduit.c`, and DSA stubs with the conduit setup and timestamp validation routines.

## Dependencies
Consumers need DSA port definitions and netdevice structures from broader networking headers. The timestamp validator signature depends on `struct kernel_hwtstamp_config`.

## Integration Points
`dsa.c` uses conduit setup/teardown during tree lifecycle. DSA user/netdevice code uses the LAG helpers and timestamp validation through stubs.

## Risks
Because this is an internal header, signature changes must be synchronized with all DSA core callers and the `dsa_stubs` bridge used by built-in networking code.

## Test and Build Signals
Compilation of DSA core files is the primary signal. Runtime behavior is validated through the implementation reports for `conduit.c` and `dsa.c`.
