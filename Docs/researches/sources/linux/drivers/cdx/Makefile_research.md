# Research: sources/linux/drivers/cdx/Makefile

## Purpose
This Makefile wires the CDX core, controller subtree, and MSI support into Kbuild. It maps the `CONFIG_CDX_BUS` symbol to concrete object files.

## Important APIs/data structures
- `obj-$(CONFIG_CDX_BUS) += cdx.o controller/`
- `obj-$(CONFIG_CDX_BUS) += cdx_msi.o`

## Control flow
- When `CONFIG_CDX_BUS=y`, Kbuild compiles `cdx.c`, descends into `drivers/cdx/controller`, and also compiles `cdx_msi.c`.
- When the symbol is disabled, none of these compilation units are included.

## Dependencies
- Depends entirely on `drivers/cdx/Kconfig` defining `CONFIG_CDX_BUS`.
- The controller subtree has its own Makefile and Kconfig, but this file is the parent that includes it.

## Integration points
- Bridges top-level bus configuration to the core bus implementation and MSI domain support.
- Ensures controller support is packaged as part of the same feature family rather than being independently reachable from the parent directory.

## Risks
- `cdx_msi.o` is keyed only off `CONFIG_CDX_BUS`, so MSI support is always built with the bus core even if runtime MSI use is gated by `CONFIG_GENERIC_MSI_IRQ`.
- Any future attempt to split core vs transport functionality would need new config symbols; this file currently keeps them tightly coupled.

## Test/build signals
- Build success for `CONFIG_CDX_BUS=y` is the main signal.
- Missing symbols in `cdx.o`, `cdx_msi.o`, or the controller subtree would surface as link failures from this aggregation point.
