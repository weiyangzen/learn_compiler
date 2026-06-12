# Research: sources/linux/drivers/net/phy/qcom/qca808x.c

## Purpose
`qca808x.c` implements Qualcomm QCA8081 PHY support, including 1G/2.5G capability handling, fast retrain and master/slave seed tuning, SGMII versus 2500BASE-X interface selection, cable testing, LED control, WoL, tunables, and PHY statistics.

## Important APIs/Data Structures
- `struct qca808x_priv` stores global LED polarity mode and accumulated `qcom_phy_hw_stats`.
- `qca808x_phy_fast_retrain_config()` writes multiple PMA/PMD and PCS thresholds/debug values for 2.5G fast retrain.
- `qca808x_phy_ms_seed_enable()` configures a randomized lower master/slave seed to encourage slave mode.
- LED callbacks support three LEDs, netdev trigger offload, brightness, blink, and global polarity.
- Driver callbacks include get-features, config-init, config-aneg, read-status, soft-reset, cable-test, link-change, interrupts, WoL, tunables, and stats.

## Control Flow
Probe allocates private data and initializes LED polarity as unspecified. Config-init defaults LEDs to active high unless overridden, programs 802.3az AFE/training values, applies fast retrain and master/slave seed logic when 2.5G is supported, fills possible host interfaces, enables qcom counters, and sets 10M ADC threshold. Feature detection reads Clause 45 PMA abilities, manually adds autonegotiation, and clears 2.5G support on 1G-only chip variants.

Autonegotiation first applies shared MDIX configuration, optionally programs forced Clause 45 PMA settings, updates 2.5G advertisement in `MDIO_AN_10GBT_CTRL`, and delegates to `__genphy_config_aneg()`. Status reads 2.5G link-partner advertisement, uses generic status plus the shared AT803x-specific status decoder with the QCA808x speed mask, then selects SGMII or 2500BASE-X interface based on negotiated speed. On link-down it refreshes master/slave seed state unless a fault or preferred-master configuration requires disabling it. Cable-test start forces MDI, full-duplex 1000base-T, disables hibernation, and writes thresholds; status collection is shared with `qcom-phy-lib.c`.

## Dependencies
- Uses phylib, Clause 45 generic helpers, ethtool LED trigger bits, random seed generation, and shared qcom/AT803x helpers.
- Depends on `qcom.h` for register definitions and shared helper prototypes.

## Integration Points
- Registers a single QCA8081 PHY ID through `module_phy_driver()`.
- Integrates with ethtool tunables, WoL, LED class hardware control, cable-test netlink, and PHY statistics APIs.
- Link-change notification toggles the neighboring SerDes FIFO reset using MDIO address `phydev->mdio.addr + 1`.
- Provides `possible_interfaces` to phylink/phylib so MAC drivers can validate SGMII and 2500BASE-X operation.

## Risks
- Master/slave seed handling is subtle; disabling or randomizing it at the wrong time can cause persistent link failures with another QCA8081.
- Some register programming is based on magic threshold/debug values, so variant detection must remain correct.
- LED polarity is global despite per-LED API calls; mismatched DT or user requests are rejected.
- Link-change FIFO reset assumes a neighboring SerDes MDIO address convention.
- 1G-only chips expose misleading 2.5G ability bits and must be filtered.

## Test/Build Signals
- Build requires `CONFIG_QCA808X_PHY` and the shared qcom helper library.
- Runtime coverage should include 1G-only and 2.5G QCA8081 variants, autonegotiated and forced modes, SGMII/2500BASE-X switching, cable test, LED trigger/off/blink/polarity operations, WoL, downshift tunables, and stats accumulation.
