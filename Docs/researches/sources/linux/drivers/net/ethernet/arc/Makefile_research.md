# Research: sources/linux/drivers/net/ethernet/arc/Makefile

## Purpose
This Makefile wires ARC Ethernet objects into the kernel build. It defines the shared ARC EMAC composite object and optional Rockchip glue object.

## Important APIs/Data Structures
`arc_emac-objs := emac_main.o emac_mdio.o` declares a composite module or built-in object. `obj-$(CONFIG_ARC_EMAC_CORE) += arc_emac.o` builds the core when selected. `obj-$(CONFIG_EMAC_ROCKCHIP) += emac_rockchip.o` builds the platform glue.

## Control Flow
Kbuild expands the `obj-*` variables based on Kconfig values. If `ARC_EMAC_CORE` is built, Kbuild links `emac_main.o` and `emac_mdio.o` into `arc_emac.o`. If Rockchip support is enabled, `emac_rockchip.o` is built alongside it.

## Dependencies
The Makefile depends on the symbols defined in `Kconfig` and on source files `emac_main.c`, `emac_mdio.c`, and `emac_rockchip.c`. Only `emac_main.c` is in this work item; the Makefile still reveals the expected companion files.

## Integration Points
This file integrates the ARC EMAC driver into the Linux networking driver build. It also determines module composition, so exported symbols from `emac_main.c` can be consumed by the Rockchip glue object.

## Risks
Changing object composition can break symbol availability or module loading. If `emac_mdio.o` is omitted, `arc_mdio_probe` and `arc_mdio_remove` references from `emac_main.c` will fail to link.

## Test/Build Signals
Build with `CONFIG_ARC_EMAC_CORE=y/m` should produce `arc_emac.o` from the two core objects. Build with `CONFIG_EMAC_ROCKCHIP=y/m` should also compile `emac_rockchip.o` and select the core.
