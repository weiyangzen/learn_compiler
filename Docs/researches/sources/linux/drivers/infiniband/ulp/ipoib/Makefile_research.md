# Research: sources/linux/drivers/infiniband/ulp/ipoib/Makefile

## Purpose
This Makefile composes the IP-over-InfiniBand driver object `ib_ipoib.o` from core source files and optional connected-mode/debug objects based on Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_INFINIBAND_IPOIB) += ib_ipoib.o` declares the IPoIB module or built-in object.
- `ib_ipoib-y` always includes `ipoib_main.o`, `ipoib_ib.o`, `ipoib_multicast.o`, `ipoib_verbs.o`, `ipoib_vlan.o`, `ipoib_ethtool.o`, and `ipoib_netlink.o`.
- `ib_ipoib-$(CONFIG_INFINIBAND_IPOIB_CM) += ipoib_cm.o` conditionally adds connected-mode implementation.
- `ib_ipoib-$(CONFIG_INFINIBAND_IPOIB_DEBUG) += ipoib_fs.o` conditionally adds debugfs/debug support.

## Control Flow
When base IPoIB is enabled, Kbuild links the always-on object list into `ib_ipoib.o`. Optional object variables are expanded according to the selected Kconfig booleans. The resulting composite object becomes either a module or part of vmlinux depending on the base tristate selection.

## Dependencies
This file depends on Kbuild composite-object syntax and the Kconfig symbols from `ipoib/Kconfig`. The listed object files depend on RDMA core, netdevice, multicast, VLAN, ethtool, and netlink facilities, though those source files are outside this work item.

## Integration Points
`drivers/infiniband/ulp/Makefile` enters this directory when `CONFIG_INFINIBAND_IPOIB` is set. The base and optional objects implement the runtime features described in `ipoib/Kconfig`, including connected mode and debugfs support.

## Risks
The Makefile must stay synchronized with actual source file names and Kconfig options. Missing optional object linkage would make a selected Kconfig feature unavailable at link time, while unconditional linkage of optional files could introduce unresolved symbols or unwanted feature cost.

## Test/Build Signals
Build signals include `ib_ipoib.o` containing the seven core objects for every enabled IPoIB build, `ipoib_cm.o` appearing only with connected mode, and `ipoib_fs.o` appearing only with debug. Matrix builds should cover `INFINIBAND_IPOIB=m/y`, connected mode on/off, and debug on/off.
