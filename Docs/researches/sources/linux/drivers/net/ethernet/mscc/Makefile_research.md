# Research: sources/linux/drivers/net/ethernet/mscc/Makefile

## Purpose
This Makefile assembles the Microsemi Ocelot switch library and the Ocelot platform switch driver from their component objects.

## Important APIs/data structures
The Makefile builds `mscc_ocelot_switch_lib.o` when `CONFIG_MSCC_OCELOT_SWITCH_LIB` is enabled. Its base object list includes `ocelot.o`, `ocelot_devlink.o`, `ocelot_flower.o`, `ocelot_io.o`, `ocelot_mm.o`, `ocelot_police.o`, `ocelot_ptp.o`, `ocelot_stats.o`, `ocelot_vcap.o`, and `vsc7514_regs.o`; `ocelot_mrp.o` is added when `CONFIG_BRIDGE_MRP` is enabled.

The Makefile builds `mscc_ocelot.o` when `CONFIG_MSCC_OCELOT_SWITCH` is enabled, with `ocelot_fdma.o`, `ocelot_net.o`, and `ocelot_vsc7514.o`.

## Control flow
Kbuild links the library composite object for switchdev/DSA consumers when the library symbol is set. If the platform switch symbol is also set, Kbuild links the platform-specific driver object from its component files.

## Dependencies
The Makefile depends on Kconfig symbols `MSCC_OCELOT_SWITCH_LIB`, `BRIDGE_MRP`, and `MSCC_OCELOT_SWITCH`. It also depends on all listed source files being present and compatible with the selected kernel subsystems.

## Integration points
This is the build integration point for `ocelot.c` and its companion Ocelot modules. `ocelot.c` is part of the shared library, while platform netdev and FDMA pieces are grouped under the platform driver composite object.

## Risks
Object grouping matters for symbol visibility and module composition. Moving `ocelot.o` out of the library would break consumers that rely on exported Ocelot helper APIs. Optional `ocelot_mrp.o` must remain conditional on bridge MRP support.

## Test/build signals
Build signals include correct composite object creation for library-only and full platform-driver configurations, optional MRP object inclusion only when configured, and successful module dependency resolution for exported Ocelot symbols.
