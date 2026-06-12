# Research: sources/linux/include/linux/pcs/pcs-xpcs.h

## Purpose
Declares the Synopsys DesignWare XPCS helper interface used by Ethernet drivers and phylink to create, configure, identify, and destroy XPCS instances.

## Important APIs/Data Structures
AN mode macros define supported operating modes: `DW_AN_C73`, `DW_AN_C37_SGMII`, `DW_2500BASEX`, `DW_AN_C37_1000BASEX`, and `DW_10GBASER`.

`enum dw_xpcs_pcs_id` identifies PCS implementations, including native ID, NXP SJA1105/SJA1110 IDs, the DesignWare XPCS ID, and an all-bits mask. `enum dw_xpcs_pma_id` identifies native, multiple DesignWare PMA generations and speeds, Wangxun TXGBE 10G PMA, and Meta FBNIC 100G PMA. `struct dw_xpcs_info` pairs PCS and PMA identifiers. `struct dw_xpcs` is intentionally opaque.

APIs include `xpcs_to_phylink_pcs`, `xpcs_get_an_mode`, `xpcs_config_eee_mult_fact`, `xpcs_create_mdiodev`, `xpcs_create_fwnode`, `xpcs_destroy`, `xpcs_create_pcs_mdiodev`, and `xpcs_destroy_pcs`.

## Control Flow
Drivers create an XPCS object from an MDIO bus/address or firmware node. They can convert it to `struct phylink_pcs` for phylink integration, query the autonegotiation mode for a `phy_interface_t`, and configure EEE multiplier behavior. Teardown calls `xpcs_destroy` for a `struct dw_xpcs` or `xpcs_destroy_pcs` for the convenience `phylink_pcs` wrapper.

## Dependencies
Includes clock, firmware-node, MDIO, PHY, phylink, and type headers: `linux/clk.h`, `linux/fwnode.h`, `linux/mdio.h`, `linux/phy.h`, `linux/phylink.h`, and `linux/types.h`.

## Integration Points
This header is the shared interface between DesignWare XPCS hardware support, MDIO/fwnode discovery, phylink, PHY interface mode handling, and Ethernet MAC drivers. The ID enums allow implementation code to select PCS/PMA-specific behavior while keeping users on an opaque handle.

## Risks
Create/destroy variants must match the handle type. Passing a `phylink_pcs` wrapper to `xpcs_destroy` or a `dw_xpcs` handle to `xpcs_destroy_pcs` would be a type/lifetime error. Interface mode support depends on hardware IDs and `phy_interface_t`; unsupported combinations should be handled by `xpcs_get_an_mode` return values. EEE multiplier configuration is a small unvalidated `u8`, so callers must use hardware-appropriate values.

## Test/Build Signals
Build coverage should include MDIO-created and firmware-node-created users, phylink users, and MAC drivers that request multiple interface modes. Runtime tests should verify ID detection, AN mode selection for SGMII/1000BASE-X/2500BASE-X/10GBASE-R/Clause 73 paths, phylink conversion, EEE multiplier programming, and cleanup through both destroy APIs.
