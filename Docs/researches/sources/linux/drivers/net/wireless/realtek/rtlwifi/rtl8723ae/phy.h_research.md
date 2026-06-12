# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.h

## Purpose
`phy.h` defines RTL8723AE PHY constants, table-related enums, helper structs, and function prototypes for BB/RF configuration, TX power, channel/bandwidth switching, calibration, and RF power state.

## Important APIs and Data Structures
- Constants define command-array sizes, IQK limits, RF path count, TX power limits, EFUSE content offsets, and calibration register counts.
- Enums describe hardware blocks, baseband config table types, rate-offset areas, and antenna-path bit patterns.
- `struct r_antenna_select_ofdm` and `struct r_antenna_select_cck` model antenna-selection bitfields.
- `struct efuse_contents` and `struct tx_power_struct` summarize parsed EFUSE/TX-power layouts, though the implementation primarily uses `struct rtl_efuse`.
- Prototypes expose the PHY implementation functions from `phy.c`.

## Control Flow
No executable flow exists in this header. It constrains `phy.c` by defining fixed array sizes, RF path assumptions, and public prototypes.

## Dependencies
- Requires kernel/mac80211 and rtlwifi types such as `struct ieee80211_hw`, `enum radio_path`, `enum wireless_mode`, `enum io_type`, `enum rf_pwrstate`, and `enum nl80211_channel_type`.
- Coordinates with `table.h` arrays and shared RTL8723 common PHY functions.

## Integration Points
- Included by `hw.c`, `rf.c`, `sw.c`, and `trx.c`.
- `sw.c` maps many prototypes into `rtl_hal_ops`.
- `rf.c` uses the RF configuration prototype and TX power limits from this header.

## Risks
- Duplicate definitions of `IQK_ADDA_REG_NUM` and `IQK_DELAY_TIME` are benign but invite maintenance confusion.
- `RT_CANNOT_IO(hw)` is hardcoded to `false`, weakening caller-visible IO-stop checks in `phy.c`.
- Prototype `rtl92c_phy_config_rf_with_feaderfile()` appears misspelled and is not implemented in the listed source set; it can mislead maintainers.

## Test and Build Signals
- Compile checks verify all prototypes match their definitions except unused legacy declarations.
- Runtime effects are tested through `phy.c` callers: BB/RF init, channel/bandwidth switching, calibration, and RF power transitions.
