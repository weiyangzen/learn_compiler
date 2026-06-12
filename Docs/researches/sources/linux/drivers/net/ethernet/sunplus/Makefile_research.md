# Research: sources/linux/drivers/net/ethernet/sunplus/Makefile

## Purpose
This Makefile wires the Sunplus SP7021 Ethernet driver into the kernel build when `CONFIG_SP7021_EMAC` is enabled.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_SP7021_EMAC)` and `sp7021_emac-objs`. The module/built-in target is `sp7021_emac.o`, composed from `spl2sw_driver.o`, `spl2sw_int.o`, `spl2sw_desc.o`, `spl2sw_mac.o`, `spl2sw_mdio.o`, and `spl2sw_phy.o`.

## Control Flow
When Kconfig sets `CONFIG_SP7021_EMAC=y`, the object group is linked built-in. When it is `m`, the same object group becomes the `sp7021_emac` module. When disabled, no Sunplus objects from this Makefile are built.

## Dependencies
This file depends on the Kbuild system and the `CONFIG_SP7021_EMAC` symbol from the adjacent Kconfig file. The listed object files must exist in the same directory and provide the driver, interrupt, descriptor, MAC, MDIO, and PHY pieces.

## Integration Points
The Makefile is the build-system bridge between the Sunplus Kconfig selection and the SP7021 implementation files. The resulting module name matches the Kconfig help text: `sp7021_emac`.

## Risks
Any rename or removal of the listed implementation objects will break the build. The split object list means link order can matter if initcall/static symbol dependencies are order-sensitive. The Makefile does not build anything for the vendor gate alone; only `CONFIG_SP7021_EMAC` has an object target.

## Test/Build Signals
Build tests should cover `CONFIG_SP7021_EMAC=y`, `CONFIG_SP7021_EMAC=m`, and disabled configurations. A module build should produce `sp7021_emac.ko`; a built-in build should link the same six objects into the kernel image.
