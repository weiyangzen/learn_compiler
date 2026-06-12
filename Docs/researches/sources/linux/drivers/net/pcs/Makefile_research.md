# Research: sources/linux/drivers/net/pcs/Makefile

## Purpose
This Makefile wires PCS Kconfig symbols to the object files built for the Linux PCS driver directory.

## Important APIs/Data Structures
- `pcs_xpcs-$(CONFIG_PCS_XPCS)` composes the XPCS module from `pcs-xpcs.o`, `pcs-xpcs-plat.o`, `pcs-xpcs-nxp.o`, and `pcs-xpcs-wx.o`.
- `obj-$(CONFIG_PCS_XPCS)` builds the composite `pcs_xpcs.o`.
- Other `obj-*` lines build Lynx, MediaTek LynxI, and Renesas MIIC drivers.

## Control Flow
There is no runtime control flow. Kbuild evaluates configuration symbols and links the selected object files.

## Dependencies
It depends on Kconfig symbol names matching `Kconfig` and source file names matching the objects listed here.

## Integration Points
This is the build integration for the PCS files in this work item. XPCS vendor-specific PMA helpers are linked into the same module as the core and platform driver.

## Risks
Because XPCS is a composite object, missing one vendor/helper object would break symbol resolution for PMA callbacks or platform registration. Renaming source files or Kconfig symbols requires synchronized Makefile changes.

## Test/Build Signals
Kbuild should produce `pcs_xpcs` with all four XPCS objects when `CONFIG_PCS_XPCS` is enabled, and separate objects/modules for `pcs-lynx`, `pcs-mtk-lynxi`, and `pcs-rzn1-miic` when their symbols are enabled.
