# Research: sources/linux/drivers/net/ethernet/tehuti/Makefile

## Purpose

This Makefile maps Tehuti Kconfig symbols to kernel objects. It builds the legacy Tehuti driver as a single object and builds the TN40xx driver as a composite module from its main, MDIO, and phylink source files.

## Important APIs/Data Structures

- `obj-$(CONFIG_TEHUTI) += tehuti.o` builds `tehuti.c` when the legacy driver is enabled.
- `tn40xx-y := tn40.o tn40_mdio.o tn40_phy.o` defines the object list for the composite TN40xx module.
- `obj-$(CONFIG_TEHUTI_TN40) += tn40xx.o` builds the composite TN40xx module when its Kconfig symbol is enabled.

## Control Flow

- Kbuild expands the `obj-*` assignments according to the selected configuration.
- For `CONFIG_TEHUTI_TN40`, Kbuild first compiles `tn40.c`, `tn40_mdio.c`, and `tn40_phy.c`, then links them into `tn40xx.o`.
- For `CONFIG_TEHUTI`, Kbuild compiles `tehuti.c` directly into `tehuti.o`.

## Dependencies

- Depends on symbol definitions from the same directory's `Kconfig`.
- Depends on internal source-level interfaces declared by `tn40.h`; `tn40.c` calls functions implemented by `tn40_mdio.c` and `tn40_phy.c`.
- Depends on kernel Kbuild composite-object conventions where `<module>-y` lists member objects.

## Integration Points

- Integrates with the parent Ethernet driver build by exposing object targets under this directory.
- Integrates with module naming: the TN40xx module is named from `tn40xx.o`, matching the Kconfig help text.
- Integrates with firmware metadata because both C drivers declare firmware requirements via `MODULE_FIRMWARE()`.

## Risks

- Adding a new TN40xx helper source without updating `tn40xx-y` would compile declarations but fail at link time if functions are referenced.
- Renaming `tn40xx.o` would change the module name advertised by Kconfig and expected by packaging.
- The legacy and TN40xx drivers are built independently; shared register concepts are duplicated rather than factored through this Makefile.

## Test/Build Signals

- Build signal: `make M=drivers/net/ethernet/tehuti` with the relevant config should produce `tehuti.o` and/or the composite `tn40xx.o`.
- Link signal: unresolved symbols between `tn40.o`, `tn40_mdio.o`, and `tn40_phy.o` indicate a stale `tn40xx-y` list or header mismatch.
- Module signal: `modinfo tn40xx` should show firmware declarations from the linked objects.
