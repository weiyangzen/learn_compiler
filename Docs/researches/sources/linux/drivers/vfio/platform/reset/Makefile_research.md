# Research: sources/linux/drivers/vfio/platform/reset/Makefile

## Purpose
This Makefile builds the optional VFIO platform reset helper modules for specific SoC devices. It links each Kconfig reset option to its implementation object.

## Important APIs/data structures
The composite object names are `vfio-platform-calxedaxgmac-y` and `vfio-platform-amdxgbe-y`, both mapping to single source files. Broadcom FlexRM is listed directly as `vfio_platform_bcmflexrm.o`.

## Control flow
Kbuild adds `vfio-platform-calxedaxgmac.o`, `vfio-platform-amdxgbe.o`, or `vfio_platform_bcmflexrm.o` according to the matching `CONFIG_VFIO_PLATFORM_*_RESET` symbol.

## Dependencies
This file depends on reset Kconfig symbols from the same directory and on the parent platform Makefile descending into `reset/` when `CONFIG_VFIO_PLATFORM_BASE` is enabled.

## Integration points
The built modules provide runtime reset handlers that register with the common VFIO platform reset registry via `module_vfio_reset_handler()`.

## Risks
The object naming style is mixed: two modules use hyphenated composite object names and Broadcom uses the underscore source object directly. Future additions should follow an existing pattern deliberately to avoid module name surprises.

## Test/build signals
Build signals are generation of the expected reset module object for each enabled symbol and absence of reset objects when all reset symbols are disabled.
