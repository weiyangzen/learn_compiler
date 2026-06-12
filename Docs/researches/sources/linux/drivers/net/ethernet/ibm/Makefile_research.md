# Research: sources/linux/drivers/net/ethernet/ibm/Makefile

## Purpose

This Makefile connects IBM Ethernet Kconfig symbols to the objects and subdirectories built under `drivers/net/ethernet/ibm`. It is small but important build glue for the IBM vendor driver family.

## Important APIs/Data Structures

- `obj-$(CONFIG_IBMVETH) += ibmveth.o` builds the IBM LAN Virtual Ethernet driver.
- `obj-$(CONFIG_IBMVNIC) += ibmvnic.o` builds the IBM Virtual NIC driver.
- `obj-$(CONFIG_IBM_EMAC) += emac/` descends into the EMAC subdirectory.
- `obj-$(CONFIG_EHEA) += ehea/` descends into the eHEA subdirectory.

## Control Flow

During kbuild evaluation, each `obj-$()` line expands according to the corresponding configuration symbol. Built-in selections add objects or directories to the built-in link, module selections build modules, and disabled symbols omit the target entirely.

## Dependencies

This file depends on symbols declared by `sources/linux/drivers/net/ethernet/ibm/Kconfig` and the included EMAC Kconfig. It also depends on the corresponding object sources and subdirectory Makefiles being present.

## Integration Points

The parent network driver Makefile enters this IBM directory, and this file then dispatches to individual driver modules. The `emac/` and `ehea/` directory entries integrate with their own Makefiles to compose multi-file modules.

## Risks

Incorrect symbol names here silently drop drivers from the build even if Kconfig exposes them. Converting a subdirectory entry to an object entry, or vice versa, would break multi-file module composition for EMAC or eHEA.

## Test/Build Signals

Build signals are visible in kbuild output: `CONFIG_EHEA=m` should build `ehea/ehea.ko`, `CONFIG_IBM_EMAC=m` should build `emac/ibm_emac.ko`, and built-in configurations should include those directories in `built-in.a`. A missing-object error points directly to a mismatch between this Makefile and the source tree.
