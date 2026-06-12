# Research: sources/linux/drivers/net/pcs/pcs-xpcs-nxp.c

## Purpose
This file provides NXP-specific PMA configuration callbacks used by the DesignWare XPCS core for SJA1105 and SJA1110 devices.

## Important APIs/Data Structures
- `nxp_sja1105_sgmii_pma_config()` inverts TX polarity via `DW_VR_MII_DIG_CTRL2`.
- `nxp_sja1110_sgmii_pma_config()` configures SJA1110 PMA for SGMII.
- `nxp_sja1110_2500basex_pma_config()` configures SJA1110 PMA for 2500BASE-X.
- Internal `nxp_sja1110_pma_config()` sequences PLL, lane driver, termination, datapath, signal detector, power/reset, and CTLE registers.

## Control Flow
SJA1105 configuration is a single vendor register write. SJA1110 configuration performs a linear sequence of register writes/modifies and stops immediately on the first MDIO/XPCS access error. The public SGMII and 2500BASE-X wrappers supply different PLL divider and CTLE constants.

## Dependencies
It depends on `linux/pcs/pcs-xpcs.h` and internal XPCS register/helper definitions from `pcs-xpcs.h`. It uses `xpcs_write()` and `xpcs_modify()` from the XPCS core.

## Integration Points
`pcs-xpcs.c` references these functions in NXP compatibility tables so the PMA callback runs during XPCS phylink configuration for matching device IDs and interfaces.

## Risks
The register constants are hardware-specific and order-sensitive. There is no rollback if a later write fails after earlier PMA programming succeeded. Constants must match board reference clocks and the specific SJA1110 operating mode.

## Test/Build Signals
Build signals require this file to link into the `pcs_xpcs` composite object. Runtime signals are successful SJA1105 SGMII polarity correction and SJA1110 SGMII/2500BASE-X links after the XPCS core calls the PMA callback.
