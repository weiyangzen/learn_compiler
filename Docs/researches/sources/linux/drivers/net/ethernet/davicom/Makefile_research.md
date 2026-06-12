# Research: sources/linux/drivers/net/ethernet/davicom/Makefile

## Purpose
This Makefile connects Davicom Kconfig symbols to their driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_DM9000) += dm9000.o` builds the DM9000 driver when enabled.
- `obj-$(CONFIG_DM9051) += dm9051.o` builds the DM9051 SPI driver when enabled.

## Control Flow
Kbuild includes each object as built-in, module, or not at all based on the corresponding tristate symbol.

## Dependencies
Depends on Kbuild and symbols defined in `davicom/Kconfig`.

## Integration Points
Integrates Davicom Ethernet drivers into the kernel Ethernet build under the vendor directory.

## Risks
Object names must stay synchronized with source files and Kconfig symbols; otherwise enabled drivers will not build.

## Test/Build Signals
Kernel builds with `CONFIG_DM9000` and/or `CONFIG_DM9051` enabled should compile the corresponding object or module.
