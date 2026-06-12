# Research: sources/linux/drivers/phy/cadence/Makefile

## Purpose
This Makefile maps Cadence PHY Kconfig symbols to the object files built by the kernel build system.

## Important APIs/data structures
The file contains five `obj-$(CONFIG_...)` assignments: `phy-cadence-torrent.o`, `cdns-dphy.o`, `cdns-dphy-rx.o`, `phy-cadence-sierra.o`, and `phy-cadence-salvo.o`.

## Control flow
There is no runtime flow. During the kernel build, enabled symbols from `Kconfig` expand to `y` or `m`, and kbuild includes the matching object either built-in or as a module.

## Dependencies
This file depends on the symbol definitions in `drivers/phy/cadence/Kconfig` and on the listed source files existing in the same directory. Parent directory build logic must descend into `drivers/phy/cadence` for these assignments to matter.

## Integration points
It is the build integration point for the Cadence PHY directory. `CONFIG_PHY_CADENCE_DPHY` builds `cdns-dphy.o`, `CONFIG_PHY_CADENCE_DPHY_RX` builds `cdns-dphy-rx.o`, `CONFIG_PHY_CADENCE_SIERRA` builds `phy-cadence-sierra.o`, and `CONFIG_PHY_CADENCE_SALVO` builds `phy-cadence-salvo.o`.

## Risks
Any mismatch between Kconfig symbol names and object assignments would produce a selectable driver that never builds or an object that cannot be selected. The file has no extra composite-object grouping, so each source file must be self-contained for module metadata and platform-driver registration.

## Test/build signals
The primary signal is that each Kconfig symbol produces exactly its corresponding object in built-in and module builds. A quick validation is to enable each symbol individually and verify kbuild compiles the expected `.o` without unresolved module metadata or missing source-file errors.
