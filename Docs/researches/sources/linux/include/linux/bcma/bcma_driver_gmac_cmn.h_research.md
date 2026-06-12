# Research: sources/linux/include/linux/bcma/bcma_driver_gmac_cmn.h

## Purpose
This header defines BCMA GMAC common-core constants and state for shared Ethernet MAC configuration on Broadcom SoCs.

## Important APIs/Data Structures
The header provides GMAC common register offsets and masks for switch-tag registers, parser control, MIB maximum length, PHY access/control, RGMII control, CFP/TCAM data and masks, and UDF fields. `struct bcma_drv_gmac_cmn` stores the associated BCMA core pointer and a `phy_mutex` that protects `BCMA_GMAC_CMN_PHY_ACCESS` and `BCMA_GMAC_CMN_PHY_CTL`. Read/write macros wrap BCMA 16-bit and 32-bit register access.

## Control Flow
GMAC common setup code identifies the GMAC common core, records it in the bus state, and uses the register definitions to configure shared Ethernet resources before individual MAC drivers operate. PHY access paths must take `phy_mutex` around the shared PHY registers.

## Dependencies
It depends on BCMA device types and register access via the main bus helpers.

## Integration Points
Broadcom Ethernet drivers, BCMA SoC initialization, MDIO/PHY setup, and board-specific network configuration use this state.

## Risks
Risks include applying settings to the wrong shared core, revision-specific register mismatches, failing to lock PHY accesses, and ordering problems between common-core setup and per-MAC probes.

## Test/Build Signals
Signals include Ethernet probe success, MDIO transactions, stable link configuration, and builds with BCMA GMAC common support enabled.
