# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/dm.h

## Purpose
This header declares dynamic-management constants and function prototypes for RTL8192CE. It defines thresholds for DIG, bandwidth switching, receive-path selection, rate adaptation, EDCA behavior, and dynamic transmit power.

## Important APIs/Data Structures
Key macros include `HAL_DM_DIG_DISABLE`, `HAL_DM_HIPWR_DISABLE`, OFDM/CCK table lengths, false-alarm thresholds, RX path selection thresholds, rate-adaptive states, CTS/EDCA thresholds, RF saving mode ids, and transmit high-power levels. The header declares common DM functions such as `rtl92c_dm_init`, `rtl92c_dm_watchdog`, `rtl92c_dm_write_dig`, `rtl92c_dm_check_txpower_tracking`, `rtl92c_dm_rf_saving`, and the local `rtl92ce_dm_dynamic_txpower`.

## Control Flow
The header has no runtime flow, but the constants guide the periodic DM watchdog path. The watchdog initializes or updates DIG, rate adaptation, EDCA turbo, RF saving, Bluetooth coexistence, tx-power tracking, and device-specific dynamic tx power.

## Dependencies
The declarations assume `struct ieee80211_hw` and integer types are available from includers. Implementations live partly in this directory (`dm.c`) and partly in common RTL8192C files outside this work item.

## Integration Points
`sw.c` registers `rtl92c_dm_watchdog` and `rtl92ce_dm_dynamic_txpower` in `rtl_hal_ops`. `phy_common.c` calls `rtl92c_dm_write_dig` when scan IO commands pause or restore dynamic initial gain. `hw.c` calls `rtl92c_dm_init` at the end of hardware initialization and `rtl92c_dm_check_txpower_tracking` during RF calibration setup.

## Risks
These thresholds tune hardware behavior and are not self-documenting. Changing them can affect sensitivity, false alarm handling, near-field power, and rate adaptation. Because the header declares functions implemented in common files, mismatches with shared rtl8192c code would become link or runtime integration problems.

## Test/Build Signals
Compilation of `dm.c`, `hw.c`, `phy_common.c`, and `sw.c` checks prototype consistency. Runtime validation comes from stable link quality, sane DIG values during scan and association, expected tx-power tracking logs, and no regressions in Bluetooth coexistence or EDCA behavior.
