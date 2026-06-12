# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.c

## Purpose
This file implements RTL8192CE-specific dynamic transmit-power adjustment. It decides whether the chip should reduce transmit power for near-field conditions based on smoothed received power measurements, link state, operating mode, and dynamic-management flags.

## Important APIs/Data Structures
The sole exported driver callback is `rtl92ce_dm_dynamic_txpower(struct ieee80211_hw *hw)`. It reads and updates fields in `rtlpriv->dm`, including `dynamic_txpower_enable`, `dm_flag`, `dynamic_txhighpower_lvl`, `last_dtp_lvl`, `entry_min_undec_sm_pwdb`, and `undec_sm_pwdb`. It also reads `rtl_mac` link/opmode state and `rtl_phy->current_channel`.

## Control Flow
The function exits immediately when dynamic tx power is disabled. If high-power dynamic management is disabled through `HAL_DM_HIPWR_DISABLE`, it forces the normal level. If not connected and no entry minimum power is known, it stays normal. Otherwise it selects the RSSI/PWDB source according to station, ad hoc, or AP extension-port context.

Thresholds from `dm.h` drive the state transition: very high PWDB selects `TXHIGHPWRLEVEL_LEVEL1`, moderately high PWDB with hysteresis also selects level 1, and low PWDB returns to normal. When the selected level differs from `last_dtp_lvl`, the code reprograms channel transmit power via `rtl92c_phy_set_txpower_level`.

## Dependencies
The file depends on rtlwifi core, PCI, base, firmware-common, and PHY headers. It uses `TX_POWER_NEAR_FIELD_THRESH_LVL1`, `TX_POWER_NEAR_FIELD_THRESH_LVL2`, and tx-power level constants from `dm.h`, plus common PHY transmit-power programming from `../rtl8192c/phy_common.h`.

## Integration Points
`rtl8192ce/sw.c` registers this function as `.dm_dynamic_txpower` in `rtl8192ce_hal_ops`. It is invoked by the broader dynamic-management watchdog path provided by common rtl8192c DM code. Its output directly changes the RF6052 tx-power programming path through `rtl92c_phy_set_txpower_level`.

## Risks
Threshold or hysteresis changes can cause transmit-power oscillation or excessive near-field output. The function assumes `entry_min_undec_sm_pwdb` and `undec_sm_pwdb` are maintained correctly by common DM/RX signal code. It only uses `TXHIGHPWRLEVEL_LEVEL1` and normal for RSSI thresholds, while BT-specific levels are handled elsewhere in the RF power writer.

## Test/Build Signals
Build coverage is provided by the `dm.o` object in the rtl8192ce composite module. Runtime signals include dynamic power debug messages, tx-power register rewrites when RSSI crosses thresholds, and stable throughput/range behavior near and far from an access point.
