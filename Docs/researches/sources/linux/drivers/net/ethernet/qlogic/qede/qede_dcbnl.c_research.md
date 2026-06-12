# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_dcbnl.c

## Purpose

`qede_dcbnl.c` implements QEDE's Data Center Bridging netlink operations. It adapts Linux `dcbnl_rtnl_ops` callbacks on `struct net_device` to the QED core DCB operation table behind `edev->ops->dcb`.

## Important APIs and Data Structures

- Public entry point: `qede_set_dcbnl_ops()` assigns `dev->dcbnl_ops`.
- Operation table: `static const struct dcbnl_rtnl_ops qede_dcbnl_ops`.
- Wrapper callbacks cover state, permanent hardware address, priority-group TX/RX config, bandwidth groups, PFC config/state, capabilities, number of traffic classes, application priority tables, DCBX mode, feature flags, CEE peer state, and IEEE PFC/ETS/application operations.
- Every wrapper obtains `struct qede_dev *edev = netdev_priv(netdev)` and delegates to `edev->ops->dcb`.

## Control Flow

The file has a flat adapter flow. During setup, `qede_set_dcbnl_ops()` installs the static DCBNL ops table on the netdev. When userspace queries or changes DCB settings through DCBNL, the kernel invokes one of the wrappers. The wrapper extracts `qede_dev` from the netdev and calls the corresponding QED DCB method with `edev->cdev` plus the original arguments.

The only wrapper with extra local behavior is `qede_dcbnl_ieee_setapp()`: it first updates the kernel DCB application table with `dcb_ieee_setapp()`, and only if that succeeds does it forward the application setting to QED core.

## Dependencies

- Linux headers: `types.h`, `netdevice.h`, `rtnetlink.h`, and `net/dcbnl.h`.
- QEDE private state and prototypes from `qede.h`.
- QED DCB operation table reachable as `edev->ops->dcb`.
- Built only when `CONFIG_DCB` is enabled by the local Makefile.

## Integration Points

- Netdev DCBNL registration is through `dev->dcbnl_ops`.
- QED core owns the actual hardware/firmware DCB configuration through the `dcb` ops table.
- `qede.h` exposes `qede_set_dcbnl_ops()` under `CONFIG_DCB`.
- Userspace tools such as `dcbtool`, `lldptool`, or iproute2 DCB commands indirectly reach this adapter through kernel DCBNL.

## Risks

- The wrappers assume `edev->ops`, `edev->ops->dcb`, and each callback pointer are valid; there is no per-callback NULL guard.
- The file performs little validation itself, relying on QED core and DCBNL callers for bounds and policy.
- `qede_dcbnl_ieee_setapp()` can create split behavior if kernel application table update succeeds but QED core update fails.
- Because most callbacks are direct pass-throughs, signature drift in `dcbnl_rtnl_ops` or QED DCB ops requires coordinated updates.

## Test and Build Signals

- Build coverage requires `CONFIG_DCB=y` or `m`; otherwise this object is not linked.
- Compile failures would likely indicate DCBNL API signature changes or mismatches with QED DCB operation prototypes.
- Runtime smoke tests should verify DCB state get/set, ETS/PFC query and update, application priority add/remove, and DCBX mode changes.
- No local tests are present; validation depends on kernel DCBNL paths and hardware/firmware support exposed by QED core.
