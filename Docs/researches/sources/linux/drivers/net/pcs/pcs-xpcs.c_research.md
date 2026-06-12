# Research: sources/linux/drivers/net/pcs/pcs-xpcs.c

## Purpose
This file is the core Synopsys DesignWare XPCS phylink library. It identifies XPCS devices, exposes constructors/destructors, validates supported link modes, configures autonegotiation and PCS modes, reads link state, handles EEE, and delegates vendor PMA quirks.

## Important APIs/Data Structures
- `struct dw_xpcs_compat` maps a `phy_interface_t` to supported ethtool modes, AN mode, and optional PMA callback.
- `struct dw_xpcs_desc` maps device IDs to compatibility tables.
- Exported APIs include `xpcs_create_mdiodev()`, `xpcs_create_pcs_mdiodev()`, `xpcs_create_fwnode()`, `xpcs_destroy()`, `xpcs_destroy_pcs()`, `xpcs_get_an_mode()`, `xpcs_to_phylink_pcs()`, and `xpcs_config_eee_mult_fact()`.
- `xpcs_phylink_ops` implements phylink PCS callbacks.

## Control Flow
Creation allocates an XPCS wrapper, enables optional clocks, reads PCS/PMA IDs unless supplied by platform data, selects a descriptor, populates supported interfaces, and sets polling/reset behavior. Configuration switches interface mode, optionally resets, programs Clause 73 or Clause 37 autonegotiation, 2500BASE-X, 10GBASE-R, and vendor PMA callbacks. State readout dispatches by AN mode, checks faults, resolves C73/C37/2500BASE-X states, and can soft-reset/reconfigure on C73 faults. Link-up handles USXGMII and forced SGMII/1000BASE-X. EEE callbacks write vendor EEE registers.

## Dependencies
It depends on MDIO Clause 45 access, phylink, ethtool linkmode helpers, clocks, firmware-node MDIO lookup, and vendor helpers in `pcs-xpcs-nxp.c` and `pcs-xpcs-wx.c`.

## Integration Points
MAC drivers instantiate this PCS by MDIO bus or fwnode, or use platform-created MMIO MDIO devices from `pcs-xpcs-plat.c`. Vendor PMA helpers extend the common core via compatibility tables.

## Risks
The file is broad and hardware-sensitive: AN mode selection, latching-low status reads, soft-reset timing, vendor mode switching, and PMA fault handling can regress links. The source snapshot shows duplicated tokens in a few functions, so build validation is mandatory.

## Test/Build Signals
Signals include creation by MDIO and fwnode, ID matching for Synopsys/NXP devices, interface validation, C73/C37/2500BASE-X/10GBASE-R config, link-state polling/interrupt behavior, EEE enable/disable, vendor PMA callbacks, and destructor clock/reference cleanup.
