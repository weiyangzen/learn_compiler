# Research: sources/linux/drivers/gpib/tms9914/Makefile

## Purpose
This Makefile connects the reusable TMS9914 GPIB library implementation to Kbuild. When `CONFIG_GPIB_TMS9914` is enabled, `tms9914.o` is built.

## Important APIs/data structures
- `obj-$(CONFIG_GPIB_TMS9914) += tms9914.o` maps the Kconfig symbol to the object produced from `tms9914.c`.

## Control flow
Kbuild includes this object only when the configuration symbol is enabled. The C file exports helper symbols for board-specific TMS9914-based drivers rather than registering a standalone `gpib_interface`.

## Dependencies
- Depends on the external `CONFIG_GPIB_TMS9914` Kconfig symbol.
- Depends on `tms9914.c` and its GPIB/TMS9914 headers being available.

## Integration points
- This build directive makes exported TMS9914 helper functions available to other GPIB drivers that link against the object/module.

## Risks
- Any future split into multiple helper sources would require a Makefile update.
- If `CONFIG_GPIB_TMS9914` is not selected by dependent drivers, exported symbols from `tms9914.c` will be unavailable.

## Test/build signals
- A build with `CONFIG_GPIB_TMS9914=y` or `m` should compile `tms9914.o` and expose its exported symbols.
- Link-time failures in dependent drivers are the primary signal that the symbol dependency is wrong.
