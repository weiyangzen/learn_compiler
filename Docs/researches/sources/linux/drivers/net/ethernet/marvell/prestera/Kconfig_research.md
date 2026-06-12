# Research: sources/linux/drivers/net/ethernet/marvell/prestera/Kconfig

## Purpose
`Kconfig` declares build-time configuration options for Marvell Prestera switch ASIC support and its PCI interface driver.

## Important APIs/Data Structures
The configuration symbols are `PRESTERA` and `PRESTERA_PCI`. `PRESTERA` is a tristate switch ASIC driver option depending on `NET_SWITCHDEV`, `VLAN_8021Q`, and either `BRIDGE` or no bridge build. It selects `NET_DEVLINK` and `PHYLINK`. `PRESTERA_PCI` is a tristate PCI interface option depending on `PCI`, `HAS_IOMEM`, and `PRESTERA`, with default `PRESTERA`.

## Control Flow
There is no runtime control flow. Kconfig resolution determines whether the core Prestera module and PCI transport module are built in, built as modules, or omitted.

## Dependencies
The file depends on kernel Kconfig symbols for switchdev, VLAN, bridge, devlink, phylink, PCI, and I/O memory support.

## Integration Points
The symbols are consumed by the Prestera Makefile to build `prestera.o` and `prestera_pci.o`. The help text documents module names for users and build systems.

## Risks
Incorrect dependencies can allow invalid builds or hide needed functionality. Selecting devlink and phylink in the core option means core code can assume those APIs are available when `PRESTERA` is enabled.

## Test/Build Signals
Build signals include `make menuconfig` showing the symbols under Marvell Ethernet options, successful builds for built-in and module configurations, and `prestera`/`prestera_pci` module outputs matching selected tristate values.
