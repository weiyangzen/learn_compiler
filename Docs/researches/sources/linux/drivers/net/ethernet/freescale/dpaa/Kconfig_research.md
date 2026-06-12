# Research: sources/linux/drivers/net/ethernet/freescale/dpaa/Kconfig

## Purpose
This file defines the Kconfig symbol for the original Freescale DPAA Ethernet driver.

## Important APIs/Data Structures
- `FSL_DPAA_ETH` is a tristate menuconfig option named "DPAA Ethernet".
- It depends on `FSL_DPAA` and `FSL_FMAN`.
- It selects `PHYLINK` and `PCS_LYNX`.

## Control Flow
When the parent Freescale vendor menu is enabled, this option becomes visible only if DPAA and FMan infrastructure are available. Selecting it enables the DPAA Ethernet module or built-in object and pulls in phylink and Lynx PCS support.

## Dependencies
The driver requires Freescale Buffer Manager/Queue Manager infrastructure through `FSL_DPAA`, FMan support through `FSL_FMAN`, and link management through `PHYLINK` and `PCS_LYNX`.

## Integration Points
The symbol is consumed by `drivers/net/ethernet/freescale/Makefile` to recurse into `dpaa/` and by `dpaa/Makefile` to build `fsl_dpa.o`.

## Risks
- Missing or incomplete FMan, BMan, or QMan support will prevent probe or compile even if the Kconfig dependency is satisfied.
- `select` forces link helpers and must remain aligned with the code paths that use phylink and PCS support.

## Test/Build Signals
Kconfig should expose the option only with `FSL_DPAA` and `FSL_FMAN`. Enabling it should build the `fsl_dpa` aggregate object from the DPAA subdirectory.
