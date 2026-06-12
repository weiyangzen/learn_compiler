# Research: sources/linux/drivers/phy/ti/phy-gmii-sel.c

## Purpose
This file implements the TI CPSW GMII-selection PHY driver. It exposes per-port generic PHYs whose `.set_mode` programs SoC control registers to select Ethernet interface modes such as MII, RMII, RGMII variants, SGMII, QSGMII, and USXGMII.

## Important APIs and Data Structures
`struct phy_gmii_sel_priv` is the global device state with SoC data, regmap, port count, register offset, and per-port PHY contexts. `struct phy_gmii_sel_phy_priv` stores a port id, mode state, RMII clock source flag, generic PHY, and regmap fields. `struct phy_gmii_sel_soc_data` describes port count, feature bits, register fields, extra modes, and QSGMII main-port count. `phy_gmii_sel_mode()` is the key `phy_ops.set_mode` implementation.

## Control Flow
Probe matches compatible data, reads optional QSGMII main-port properties, obtains a parent syscon regmap or falls back to mapping its own MMIO resource, initializes per-port regmap fields and PHYs, then registers an OF PHY provider. OF translation validates the port id and optional RMII external-clock argument and returns the port's PHY. `.set_mode` validates `PHY_MODE_ETHERNET`, translates `submode` to a hardware mode value, rejects unsupported extra modes, handles RGMII internal-delay bits, writes the port-mode field, optionally writes the RGMII-ID field, and optionally writes the RMII IO clock-enable field. Resume replays stored interface modes for all configured ports.

## Dependencies
The driver depends on generic PHY, Ethernet `phy_interface_t` mode values, OF and OF net helpers, regmap/regmap-field, syscon, platform MMIO mapping, and PM sleep callbacks.

## Integration Points
CPSW Ethernet ports use the OF PHY provider to request their port selector and call `phy_set_mode_ext()` with the desired Ethernet interface mode. SoC-specific register layouts are selected through compatible strings. The `ti,qsgmii-main-ports` property controls which ports act as QSGMII main lanes for J72xx variants.

## Risks
Incorrect `num-lanes`/address size or port counts in DT can allocate the wrong number of PHYs. Fixed-TX-delay SoCs reject RGMII modes that request additional internal delay, which can surprise board files. QSGMII main-port defaults and validation are critical for multi-port SERDES operation. Resume only restores modes that were previously set and stored in `phy_if_mode`; a mode value of zero is treated as unset.

## Test and Build Signals
Build coverage requires generic PHY and TI GMII selector support. Probe should register a PHY for every expected port and reject invalid QSGMII main-port values. Runtime validation is Ethernet link operation across MII/RMII/RGMII/SGMII modes, correct register writes for RMII external clock and RGMII delay, and suspend/resume retaining configured port modes.
