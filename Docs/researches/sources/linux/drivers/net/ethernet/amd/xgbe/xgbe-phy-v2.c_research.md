# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-phy-v2.c

## Purpose
This file implements the second-generation PHY backend for PCI XGBE devices. It supports multiple port modes, SFP modules, external MDIO PHYs, shared I2C/MDIO/GPIO ownership, redrivers, firmware mailbox rate changes, receiver reset cycles, Rx adaptation, module EEPROM reporting, and PHY implementation callbacks.

## Important APIs and Data Structures
- `struct xgbe_phy_data` stores port mode, port ID, speed bitmap, connection type, current/start mode, SFP state, external PHY state, MDIO reset configuration, redriver data, and CDR workaround state.
- SFP data is represented by `struct xgbe_sfp_eeprom`, `enum xgbe_sfp_base`, `enum xgbe_sfp_cable`, and `enum xgbe_sfp_speed`.
- `xgbe_phy_comm_lock` plus hardware mutex registers serialize access to muxed I2C/MDIO/GPIO lines.
- `xgbe_phy_perform_ratechange()` issues firmware mailbox commands for PHY mode changes.
- `xgbe_init_function_ptrs_phy_v2()` exports the implementation callback table, including SFP module info/EEPROM hooks.

## Control Flow
Initialization verifies the port is enabled, initializes the I2C controller, reads port and redriver properties from XP property registers, validates port/connection/speed compatibility, configures MDIO reset and redriver constraints, initializes supported ethtool link modes by port mode, configures external MDIO clause mode when needed, sets SFP communication/GPIO data for SFP ports, and registers an internal `mii_bus`.

Start enables I2C, configures an MDIO redriver mode if applicable, starts in the highest supported mode, resets CDR workaround state, detects SFP modules, and attaches an external PHY when present. Link status repeatedly detects SFP changes, handles module absence/Rx LOS, polls attached external PHYs, reads PCS status, performs Rx adaptation when enabled, can request AN restart, and periodically issues receiver reset cycles. Stop frees external PHYs, resets SFP state, restores CDR tracking, powers off the PHY, and stops I2C.

SFP detection reads GPIO presence signals, reads and validates EEPROM checksums through optional muxes, parses cable/base/speed information, detects external 1000Base-T SFP PHYs, updates supported/advertising masks, and exposes module EEPROM through ethtool. Autonegotiation outcome handlers cover CL37, CL37 SGMII, CL73, and CL73 with redriver-specific mode selection.

## Dependencies
This file depends on XGBE XP property registers, firmware mailbox registers, XMDIO, external MII read/write callbacks, Linux phylib, mii bus registration, I2C transfer callbacks, ethtool link-mode helpers, and hardware version data for RRC/Rx-adaptation/workaround gating. SFP support depends on PCA9545 mux and PCA9555-style GPIO conventions encoded in property registers.

## Integration Points
- Selected by PCI version data in `xgbe-pci.c` for v2/v3 devices.
- Called through generic `xgbe-mdio.c` for AN, mode changes, link status, valid-speed checks, and KR training hooks.
- Uses `xgbe-i2c.c` for SFP EEPROM, GPIO, SFP PHY-over-I2C, and I2C redriver access.
- Supplies module info and EEPROM callbacks consumed by `xgbe-ethtool.c`.
- Uses `pdata->hw_if` for external MDIO, GPIO, and MAC data-path control during Rx adaptation.

## Risks
The shared communication bus requires both software and hardware mutex acquisition; missing ownership can corrupt SFP, redriver, or MDIO transactions. SFP parsing and GPIO polarity determine supported modes and link state, so EEPROM or property mismatches can trigger wrong autonegotiation. Firmware mailbox rate changes are timeout-prone and recover with RX resets. Rx adaptation intentionally stops the data path before retraining; changing that sequence can cause packet corruption or CRC storms. External PHY quirks are vendor/part specific and may age as modules change.

## Test and Build Signals
Build signals include phylib, mdiobus, ethtool module, I2C, and XGBE mailbox macro compatibility. Runtime validation should cover each port mode, SFP insertion/removal, EEPROM reads, 1G copper SFP external PHY attach, redriver I2C/MDIO programming, CL37/CL73 outcomes, fixed-speed and autoneg modes, Rx adaptation, RRC recovery, suspend/resume through PCI, and ethtool module info/eeprom commands.
