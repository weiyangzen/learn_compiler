# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/Makefile

## Purpose
This Makefile builds the PCH Gigabit Ethernet driver from its split implementation files.

## Important APIs/Data Structures
`obj-$(CONFIG_PCH_GBE) += pch_gbe.o` declares the final kbuild target. `pch_gbe-y` lists the component objects: `pch_gbe_phy.o`, `pch_gbe_ethtool.o`, `pch_gbe_param.o`, and `pch_gbe_main.o`.

## Control Flow
When `CONFIG_PCH_GBE` is enabled, kbuild compiles each listed source file and links them into `pch_gbe.o`. Depending on the tristate value, that object is linked built-in or emitted as a module.

## Dependencies
This file depends on `CONFIG_PCH_GBE` and on the source files sharing symbols through `pch_gbe.h` and `pch_gbe_phy.h`. Cross-file references include ethtool registration, option validation, PHY helpers, MIIM control, ring setup, and reset/up/down functions.

## Integration Points
The build composition mirrors the driver architecture: `pch_gbe_main.c` owns PCI/netdev/NAPI, `pch_gbe_phy.c` owns PHY register programming, `pch_gbe_param.c` owns module option validation, and `pch_gbe_ethtool.c` owns ethtool operations.

## Risks
Because the driver links as one object, missing prototypes or mismatched symbol visibility across the split files will fail at compile or link time. Any new source file must be added to `pch_gbe-y`, and any removed file must be removed here.

## Test/Build Signals
The main build signal is successful generation of `pch_gbe.o` with all four component objects. Module builds should produce a loadable `pch_gbe` module; built-in builds should link without unresolved cross-file symbols such as `pch_gbe_check_options`, `pch_gbe_set_ethtool_ops`, and PHY helper functions.
