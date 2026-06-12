# Research: sources/linux/drivers/s390/net/Kconfig

## Purpose
This Kconfig fragment defines selectable S/390 network device driver options and their dependencies.

## Important APIs/Data Structures
Configuration symbols are `CTCM`, `SMSGIUCV`, `SMSGIUCV_EVENT`, `QETH`, `QETH_L2`, `QETH_L3`, `QETH_OSX`, `CCWGROUP`, and `ISM`. The menu depends on `NETDEVICES && S390`. Individual options encode dependencies on CCW, IUCV, QDIO, Ethernet, bridge support, PCI, and DIBS.

## Control Flow
Kconfig does not execute runtime flow. Its selection logic controls which driver objects can be built. `def_tristate` and `def_bool` defaults determine whether options default to built-in, module, or disabled under matching dependencies.

## Dependencies
The fragment depends on global kernel Kconfig symbols such as `NETDEVICES`, `S390`, `CCW`, `IUCV`, `QDIO`, `ETHERNET`, `BRIDGE`, `HAVE_MARCH_Z15_FEATURES`, `PCI`, `DIBS`, and `SMC`.

## Integration Points
The `Makefile` in the same listed folder consumes these symbols through `obj-$(CONFIG_...)` rules. `CCWGROUP` defaults on when `CTCM`, `QETH`, or `SMC` is enabled, tying s390 network drivers into grouped CCW device support.

## Risks
Defaults are broad: `QETH` and layer variants default to `y` when dependencies allow, while `CTCM` and SMSG options default to modules. Dependency mistakes can expose drivers on unsupported platforms or hide required support. `QETH_OSX` defaults to enabled only when z15 march features are unavailable, which is architecture-policy sensitive.

## Test/Build Signals
Kconfig validation is visible through `menuconfig`/`olddefconfig` results and generated `.config` values. Build effects appear in the folder Makefile through corresponding object inclusion.
