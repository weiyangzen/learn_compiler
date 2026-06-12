# Research: sources/linux/drivers/net/dsa/sja1105/Makefile

## Purpose
This Makefile defines how the SJA1105/SJA1110 DSA driver is built from its core and optional feature objects.

## Important APIs/Data Structures
The build target is `sja1105.o`, included when `CONFIG_NET_DSA_SJA1105` is enabled. The `sja1105-objs` list contains core objects for SPI access, main DSA logic, MDIO, flower, ethtool, devlink, clocking, static config, and dynamic config. Conditional object additions include `sja1105_ptp.o`, `sja1105_tas.o`, and `sja1105_vl.o`.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_NET_DSA_SJA1105)` to decide whether to build the composite driver. It then links the base object list into `sja1105.o`. The `ifdef` blocks append optional feature objects when their Kconfig symbols are enabled.

## Dependencies
This file depends on Kconfig symbols from the same directory's `Kconfig` and on the existence of all listed source objects in the SJA1105 directory. Link correctness also depends on optional-object symbols matching declarations used by core code.

## Integration Points
The Makefile connects configuration to source-level feature availability. `sja1105_devlink.o` corresponds to devlink region support, `sja1105_clocking.o` to CGU/AGU setup, and optional PTP/TAS/VL objects implement features declared in `sja1105.h` and related headers.

## Risks
Any object added to the codebase without this Makefile entry will not build. Optional objects must remain guarded by matching Kconfig symbols to avoid unresolved references or unused feature code. The base object list is broad, so changes in core headers can affect all linked units.

## Test/Build Signals
Build signals are successful `sja1105.o` linkage for the base driver and each optional feature combination. Cleaning and rebuilding after toggling `CONFIG_NET_DSA_SJA1105_PTP`, `CONFIG_NET_DSA_SJA1105_TAS`, and `CONFIG_NET_DSA_SJA1105_VL` should include or exclude the expected objects.
