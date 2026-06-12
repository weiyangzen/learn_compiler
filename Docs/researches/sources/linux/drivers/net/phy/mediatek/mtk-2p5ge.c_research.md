# Research: sources/linux/drivers/net/phy/mediatek/mtk-2p5ge.c

## Purpose

This file implements the MediaTek MT7988 built-in 2.5GbE PHY driver. It loads MCU firmware into the PHY's PMB memory, configures internal PHY behavior, exposes 10/100/1000/2500 status and rate matching, and wires LED control through shared MediaTek PHY LED helpers.

## Important APIs and Data Structures

- `MTK_2P5GPHY_ID_MT7988` is the supported PHY model ID.
- Firmware constants define the PMB firmware path, expected size, PMB physical base/length, MCU CSR base/length, and `MD32_EN_CFG` control bit.
- `mt798x_2p5ge_phy_load_fw()` maps the firmware and MCU regions, requests firmware, validates size, stalls/restarts the MCU, copies firmware words into PMB memory, and resets the PHY.
- PHY callbacks include `mt798x_2p5ge_phy_probe()`, `mt798x_2p5ge_phy_config_init()`, `mt798x_2p5ge_phy_config_aneg()`, `mt798x_2p5ge_phy_get_features()`, `mt798x_2p5ge_phy_read_status()`, and `mt798x_2p5ge_phy_get_rate_matching()`.
- LED callbacks use shared helpers: `mtk_phy_led_num_dly_cfg()`, `mtk_phy_hw_led_blink_set()`, `mtk_phy_hw_led_on_set()`, `mtk_phy_led_hw_is_supported()`, `mtk_phy_hw_ctrl_get()`, and `mtk_phy_hw_ctrl_set()`.
- `mtk_2p5gephy_driver[]` registers the phylib driver entry and `mtk_2p5ge_phy_tbl[]` provides the MDIO module alias.

## Control Flow

Probe validates the PHY ID, augments `phydev->c45_ids.mmds_present` because the hardware only reports PMA/PMD despite having PCS, AN, VEND1, and VEND2 MMDs, then loads firmware. After firmware load it sets LED0 default behavior to link on/off and LED1 to TX/RX blink, switches pinctrl to the `i2p5gbe-led` state, allocates `struct mtk_socphy_priv`, stores it in `phydev->priv`, and initializes shared LED state.

Firmware loading maps fixed physical PMB and MCU CSR regions, requests `mediatek/mt7988/i2p5ge-phy-pmb.bin`, validates the exact firmware size, optionally resets the PHY if the MCU is already enabled, powers down the PHY, writes host commands to stall the MCU, copies firmware data to PMB, toggles `MD32_EN`, resets the PHY, waits for MCU stabilization, logs the firmware date/version, then releases all resources.

Configuration requires `PHY_INTERFACE_MODE_INTERNAL`. It adjusts a VEND1 LPI threshold, enables a token-ring next-page exchange bit, and enables hardware downshift through a paged AUX register. Autonegotiation uses Clause 45 AN but separately programs Clause 22 `MII_CTRL1000` for 1000BASE-T advertisement, then restarts AN when either set changed.

Status reading deliberately uses Clause 22 `genphy_update_link()` because the Clause 45 link bit can be raised before AN is finished. It reads Clause 45 LPA when appropriate, supplements 1G partner advertisement from Clause 22 `MII_STAT1000`, and derives actual speed from `PHY_AUX_CTRL_STATUS`. Linked operation reports full duplex and `RATE_MATCH_PAUSE`.

## Dependencies

The file depends on firmware loading, fixed MMIO mapping, pinctrl, phylib Clause 45 helpers, standard Clause 22 MII registers, and shared MediaTek helper declarations in `mtk.h`. Runtime depends on the external firmware blob declared by `MODULE_FIRMWARE(MT7988_2P5GE_PMB_FW)`.

## Integration Points

- Kconfig/Makefile build this source under `CONFIG_MEDIATEK_2P5GE_PHY` and select the shared MediaTek PHY library.
- phylib binds the driver through `module_phy_driver(mtk_2p5gephy_driver)`.
- LED class integration comes through phylib LED callbacks and shared helper state stored in `struct mtk_socphy_priv`.
- Board pinctrl must provide the `i2p5gbe-led` state for LED pins.
- Firmware deployment must provide `mediatek/mt7988/i2p5ge-phy-pmb.bin` with the exact expected size.

## Risks

- Firmware loading uses fixed physical addresses and exact size checks; wrong platform assumptions or wrong firmware size cause probe failure.
- The firmware copy casts firmware bytes to 32-bit words, so alignment and firmware-size assumptions matter.
- Clause 45 MMD presence is manually patched in probe. Missing or incorrect bits can break generic Clause 45 helpers.
- Status depends on vendor speed bits rather than generic resolution, so new speed modes require explicit decoding.
- Pinctrl failure is logged but does not abort probe, so LED behavior may be absent even when the PHY otherwise works.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_MEDIATEK_2P5GE_PHY` and `CONFIG_MTK_NET_PHYLIB`, plus firmware metadata emitted by `MODULE_FIRMWARE`. Runtime validation should check firmware request success, date/version log output, probe success only on internal interface mode, autonegotiation at 10/100/1000/2500, pause rate matching, correct 1G advertisement handling, LED0/LED1 behavior, and suspend/resume through generic phylib callbacks.
