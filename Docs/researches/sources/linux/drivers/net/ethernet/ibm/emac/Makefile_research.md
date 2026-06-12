# Research: sources/linux/drivers/net/ethernet/ibm/emac/Makefile

## Purpose

This Makefile defines the object composition of the IBM EMAC Ethernet driver. It links the core MAL, EMAC, and PHY support objects plus optional bridge/helper objects selected by platform configuration.

## Important APIs/Data Structures

- `obj-$(CONFIG_IBM_EMAC) += ibm_emac.o` creates the composite EMAC driver target.
- `ibm_emac-y := mal.o core.o phy.o` always includes MAL, core MAC, and PHY support.
- `ibm_emac-$(CONFIG_IBM_EMAC_ZMII) += zmii.o` adds ZMII support.
- `ibm_emac-$(CONFIG_IBM_EMAC_RGMII) += rgmii.o` adds RGMII support.
- `ibm_emac-$(CONFIG_IBM_EMAC_TAH) += tah.o` adds TAH support.

## Control Flow

Kbuild evaluates the main `CONFIG_IBM_EMAC` symbol to decide whether to build the composite object. It then expands optional object lists based on feature symbols selected by platform Kconfig. The resulting object set is linked into either a module or the built-in kernel image.

## Dependencies

This file depends on symbols declared in `sources/linux/drivers/net/ethernet/ibm/emac/Kconfig`. It also depends on the listed source files in the same directory and on platform Kconfig selecting optional feature symbols when required by hardware.

## Integration Points

The parent IBM Makefile enters this subdirectory when `CONFIG_IBM_EMAC` is enabled. The resulting `ibm_emac` composite provides the driver implementation for the EMAC Kconfig entry and ties together MAL, MAC core, PHY, and optional ZMII/RGMII/TAH hardware blocks.

## Risks

Optional hardware support is controlled entirely by config symbols. If a platform needs ZMII, RGMII, or TAH support but does not select the matching symbol, the driver can compile without code needed for that board. Conversely, adding optional objects unconditionally could break builds on platforms without those components.

## Test/Build Signals

Build signals are successful `CONFIG_IBM_EMAC=m` or built-in compilation with `mal.o`, `core.o`, and `phy.o` always linked. Enabling optional feature symbols should visibly add `zmii.o`, `rgmii.o`, or `tah.o` to the composite build and avoid unresolved references from the EMAC core.
