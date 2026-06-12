# Research: sources/linux/drivers/net/ethernet/pasemi/Kconfig

## Purpose
This Kconfig file defines the PA Semi Ethernet vendor menu and the `PASEMI_MAC` driver option for PA Semi PWRficient on-chip 1/10Gbit Ethernet controllers.

## Important APIs/Data Structures
`NET_VENDOR_PASEMI` is a boolean vendor gate that defaults to `y` and depends on `PPC_PASEMI && PCI`. `PASEMI_MAC` is a tristate driver symbol that also depends on `PPC_PASEMI && PCI` and selects `PHYLIB`.

## Control Flow
If the target configuration supports PA Semi PowerPC platforms with PCI and the vendor gate is enabled, the `PASEMI_MAC` option is visible. Enabling `PASEMI_MAC` causes the local Makefile to build the PA Semi MAC driver object list.

## Dependencies
The file depends on Kconfig, the `PPC_PASEMI` platform symbol, PCI support, and PHYLIB for PHY management in the driver.

## Integration Points
The symbol `PASEMI_MAC` is consumed by `sources/linux/drivers/net/ethernet/pasemi/Makefile`, which builds `pasemi_mac_driver.o` from the main and ethtool sources. The vendor gate is integrated from the broader Ethernet vendor Kconfig tree.

## Risks
The strict platform dependency means this driver is not normally visible outside PA Semi PPC PCI configurations. There is no `COMPILE_TEST` escape in this file, so broader build coverage may be limited. Disabling the vendor gate hides the driver option even though it does not directly build or remove objects by itself.

## Test/Build Signals
Configuration tests should verify symbol visibility only under `PPC_PASEMI && PCI`. Enabling `PASEMI_MAC` should select PHYLIB and cause the pasemi Makefile to link the main MAC and ethtool objects.
