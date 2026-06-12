# Research: sources/linux/drivers/phy/mscc/Makefile

## Purpose
This Makefile maps the Microsemi Ocelot SerDes PHY Kconfig option to its driver object. It is a small Kbuild integration file for the MSCC PHY directory.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_PHY_OCELOT_SERDES) := phy-ocelot-serdes.o`. The assignment means the object is built only when the corresponding Kconfig symbol is enabled.

## Control Flow
There is no runtime control flow. Kbuild expands the conditional object assignment during kernel compilation and includes the object as built-in or module according to the tristate value.

## Dependencies
The Makefile depends on `CONFIG_PHY_OCELOT_SERDES` from the local Kconfig and on the source file `phy-ocelot-serdes.c`.

## Integration Points
The generated object registers the Ocelot SerDes platform driver. This Makefile integrates that object into the parent PHY subsystem build.

## Risks
The main risk is drift between the Kconfig symbol and object filename. A mismatch would silently prevent the configured driver from building.

## Test/Build Signals
When `CONFIG_PHY_OCELOT_SERDES=y`, the object should be linked into the kernel; when set to `m`, it should produce a module. Disabled builds should omit it.
