# Research: sources/linux/drivers/net/phy/mediatek/mtk-ge-soc.c

## Purpose

This file implements MediaTek and Airoha SoC gigabit PHY support for MT7981, MT7988, AN7581, and AN7583 IDs. It applies extensive analog/DSP finetuning, reads efuse calibration data, performs software calibration where needed, handles MT7988 package-shared LED polarity derived from bootstraps, and exposes LED callbacks through shared MediaTek PHY helper code.

## Important APIs and Data Structures

- PHY IDs include `MTK_GPHY_ID_MT7981`, `MTK_GPHY_ID_MT7988`, `MTK_GPHY_ID_AN7581`, and `MTK_GPHY_ID_AN7583`.
- Register/mask definitions cover extended pages, token-ring debug nodes, VEND1/VEND2 MMD analog registers, LPI/EEE tuning, LED controls, GPIO bootstrap fields, and efuse bit extraction macros.
- `enum CAL_ITEM` names calibration categories: `REXT`, `TX_OFFSET`, `TX_AMP`, `TX_R50`, and `TX_VCM`.
- `struct mtk_socphy_shared` stores MT7988 package-shared boottrap bits and four `struct mtk_socphy_priv` instances, one per PHY address.
- Calibration helpers include `cal_cycle()`, efuse fill/apply helpers for REXT/TX offset/TX amplitude/TX R50, `tx_vcm_cal_sw()`, `start_cal()`, and `mt798x_phy_calibration()`.
- Configuration callbacks include `mt798x_phy_config_init()`, `mt7988_phy_probe()`, `mt7981_phy_probe()`, `an7581_phy_probe()`, `an7581_phy_led_polarity_set()`, and `an7583_phy_config_init()`.
- `mtk_socphy_driver[]` registers four phylib entries with LED, interrupt, suspend/resume, and page callbacks where applicable.

## Control Flow

MT7981 probe allocates per-PHY private LED state, initializes LED state, and runs calibration. MT7988 probe requires MDIO addresses 0 through 3, joins a PHY package with shared state, runs `mt7988_phy_probe_shared()` once per package to read bootstrap bits from a `mediatek,pio` regmap, stores the per-address private state, initializes LED state, fixes LED polarities, disables TX power saving for compliance and TX-VCM calibration, then runs calibration. Airoha probe toggles `gbe-led` pinctrl, allocates private state, and returns; AN7583 additionally clears default BMCR powerdown during config init.

`mt798x_phy_config_init()` applies per-SoC finetuning for MT7981 or MT7988, then common finetuning, then EEE/LPI tuning, and finally calibration. The finetune functions write many VEND1 MMD registers and token-ring fields to tune MLT3 shaping, DSP timing, filters, LDO behavior, EEE wake timers, gain thresholds, and related analog parameters.

Calibration first obtains the `phy-cal-data` NVMEM cell. Missing cells other than probe deferral are treated as nonfatal. Present data must contain four nonzero 32-bit words. Efuse calibration applies REXT, TX offset, TX amplitude, and TX R50 values. Software calibration is used for TX VCM, where `tx_vcm_cal_sw()` performs a binary search over reserve values using `cal_cycle()` and applies the valid threshold result while restoring analog calibration enable bits.

LED control uses shared MediaTek helpers for blink, brightness, and hardware-control rules. MT7988 LED0 polarity is derived from boottrap bits because LED pins double as bootstrap pins; LED1 uses a default polarity mask. Airoha devices expose explicit LED polarity setting via `an7581_phy_led_polarity_set()`.

## Dependencies

The file depends on phylib, shared MediaTek PHY helper functions from `mtk.h`, NVMEM calibration cells, PHY package support for MT7988, pinctrl for LED states, regmap/device-tree access for bootstrap reads, generic interrupt helpers, and standard MII/MDIO MMD accessors.

## Integration Points

- Kconfig selects `MTK_NET_PHYLIB` and `PHY_PACKAGE` for this driver.
- phylib binds through `module_phy_driver(mtk_socphy_driver)` and the MDIO ID table.
- NVMEM integration uses the cell name `phy-cal-data`.
- MT7988 package integration uses `devm_phy_package_join()`, `phy_package_probe_once()`, and shared package private data.
- Device tree must provide `mediatek,pio` for MT7988 LED polarity bootstrap reads and may provide `gbe-led` pinctrl states.
- LED class integration is through phylib LED callbacks and shared MediaTek LED helper state.

## Risks

- Calibration is hardware-sensitive. Invalid efuse data returns an error, while absent efuse data is tolerated; board expectations must match that policy.
- `mt798x_phy_calibration()` is invoked both during probe for MT7981/MT7988 and during config init, so calibration side effects and timing should remain idempotent enough for repeated calls.
- MT7988 only supports addresses 0 through 3 in this package logic; other addresses return `-EINVAL`.
- LED polarity depends on reading bootstrap bits from a regmap referenced by `mediatek,pio`; missing or wrong firmware description aborts MT7988 probe.
- Many register writes are magic analog/DSP tunings. A regression may appear only as link instability, EEE wake problems, compliance failures, or LED polarity issues rather than a direct error code.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_MEDIATEK_GE_SOC_PHY`, `CONFIG_MTK_NET_PHYLIB`, `CONFIG_PHY_PACKAGE`, NVMEM, pinctrl, and regmap dependencies. Runtime validation should cover MT7981 and MT7988 probe, package shared-data initialization only once, calibration with valid efuse data, graceful behavior when calibration data is absent, LED polarity and hardware triggers, AN7581/AN7583 LED polarity paths, AN7583 BMCR powerdown clearing, and link stability at 10/100/1000 including EEE transitions.
