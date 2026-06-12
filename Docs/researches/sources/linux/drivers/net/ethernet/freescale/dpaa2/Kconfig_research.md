# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/Kconfig

## Purpose
This Kconfig file defines DPAA2 Ethernet, optional DPAA2 Ethernet DCB support, DPAA2 PTP clock support, and DPAA2 switch support.

## Important APIs/Data Structures
- `FSL_DPAA2_ETH` is the main DPAA2 Ethernet tristate, depending on `FSL_MC_BUS` and `FSL_MC_DPIO`.
- It selects `PHYLINK`, `PCS_LYNX`, `FSL_XGMAC_MDIO`, and `NET_DEVLINK`.
- `FSL_DPAA2_ETH_DCB` is a bool enabled only when DPAA2 Ethernet and `DCB` are available.
- `FSL_DPAA2_PTP_CLOCK` depends on DPAA2 Ethernet and QorIQ PTP clock support.
- `FSL_DPAA2_SWITCH` configures the DPAA2 switch driver with bridge/switchdev and MC bus dependencies.

## Control Flow
Kconfig exposes the DCB suboption inside an `if FSL_DPAA2_ETH` block. The PTP and switch options are evaluated independently after the main Ethernet option, with their own dependencies and selected helper subsystems.

## Dependencies
The file depends on Freescale Management Complex bus/DPIO support, phylink, PCS, XGMAC MDIO, devlink, DCB, PTP, bridge, and switchdev subsystems depending on selected features.

## Integration Points
The symbols are consumed by `dpaa2/Makefile` to assemble `fsl-dpaa2-eth.o`, include optional DCB/debug files, build the PTP clock module, and build the switch module.

## Risks
- DPAA2 Ethernet selects devlink because the code registers ports and traps; removing that select would break builds.
- Optional DCB support changes the object list and netdev operation surface only when both the driver and DCB are enabled.
- PTP defaults to enabled when dependencies are met, increasing build scope.

## Test/Build Signals
Kconfig parse and menu visibility are primary signals. Build matrices should include DPAA2 Ethernet without DCB, with DCB, with PTP, and switch-only combinations to validate dependencies and object composition.
