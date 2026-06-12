# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.c

## Purpose
This file implements RTL8723AE dynamic management: dynamic initial gain (DIG), false-alarm accounting, CCK packet-detection thresholding, dynamic TX power, EDCA turbo switching, rate-adaptive mask refresh, RF power saving, and the watchdog hook that invokes Bluetooth coexistence.

## Important APIs/Data Structures
- Public APIs: `rtl8723e_dm_init`, `rtl8723e_dm_watchdog`, `rtl8723e_dm_write_dig`, `rtl8723e_dm_check_txpower_tracking`, `rtl8723e_dm_init_rate_adaptive_mask`, `rtl8723e_dm_rf_saving`, and `rtl8723e_dm_bt_coexist`.
- Core state lives in `rtlpriv->dm_digtable`, `rtlpriv->falsealm_cnt`, `rtlpriv->dm`, `rtlpriv->ra`, `rtlpriv->dm_pstable`, `rtlpriv->btcoexist`, and `rtlpriv->link_info`.
- Threshold constants and enums come from `dm.h`; shared helpers come from `../rtl8723com/dm_common.h`.

## Control Flow
Initialization sets DM type, DIG defaults, dynamic TX power, EDCA turbo, rate-adaptive masks, TX-power tracking, and BB power saving. The watchdog checks firmware power-save and RF power state under `rf_ps_lock`; when the RF is awake, it runs PWDB monitoring, DIG, false-alarm stats, BB power saving, dynamic TX power, TX power tracking, rate mask refresh, Bluetooth coexistence, and EDCA turbo. DIG updates choose RSSI or false-alarm based gain values and write OFDM AGC registers only when changed. EDCA turbo compares TX/RX byte deltas and optional Bluetooth EDCA overrides before writing BE parameters. Dynamic TX power changes trigger `rtl8723e_phy_set_txpower_level`.

## Dependencies
The file depends on rtlwifi core/base/PCI, `reg.h`, `def.h`, `phy.h`, `dm.h`, firmware definitions, common RTL8723 DM helpers, and Bluetooth coexistence entry points from `hal_btc.h`.

## Integration Points
`sw.c` registers `rtl8723e_dm_watchdog` through the chip HAL operations. PHY code supplies TX power and BB/RF register helpers. Bluetooth coexistence code is invoked from this watchdog, and firmware power-save state gates whether DM actions run.

## Risks
Most logic is threshold- and state-machine-driven; stale RSSI, false-alarm counters, or firmware power-save status can push gain, EDCA, or TX power into bad states. Several functions keep static cached register values/counters, which assume one device context. The watchdog does many MMIO writes under the RF power lock, so ordering and lock duration matter.

## Test/Build Signals
Build coverage checks cross-file DM/coexistence symbols. Runtime signals include stable RSSI reporting, no DIG oscillation, correct rate-mask updates after RSSI changes, EDCA reset when non-BE traffic appears, successful coexistence invocation, and no power-save deadlocks.
