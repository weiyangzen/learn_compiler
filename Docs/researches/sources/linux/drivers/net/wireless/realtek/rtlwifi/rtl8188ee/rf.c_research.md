# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/rf.c

## Purpose

`rf.c` implements RTL8188EE RF6052 radio configuration and transmit-power programming. It bridges efuse regulatory data, PHY state, dynamic TX power tracking, and BB/RF register writes for bandwidth, CCK power, OFDM/MCS power, and RF path initialization.

## Important APIs/Data Structures

Public functions are `rtl88e_phy_rf6052_set_bandwidth()`, `rtl88e_phy_rf6052_set_cck_txpower()`, `rtl88e_phy_rf6052_set_ofdm_txpower()`, and `rtl88e_phy_rf6052_config()`. Important state comes from `struct rtl_priv`, `struct rtl_phy`, `struct rtl_mac`, and `struct rtl_efuse`. The code uses `rtlphy->rfreg_chnlval`, `mcs_txpwrlevel_origoffset`, current channel bandwidth, efuse regulatory/power-group fields, and `rtlpriv->dm.dynamic_txhighpower_lvl`.

## Control Flow

Bandwidth setup updates bits in `RF_CHNLBW` for path A. CCK power setup builds per-path repeated-byte AGC values, applies scan/regulatory behavior, clamps bytes to `RF6052_MAX_TX_PWR`, applies `rtl88e_dm_txpower_track_adjust()`, then writes CCK TX-AGC BB registers. OFDM setup first builds OFDM and MCS base values, then for each of six rate groups computes regulatory-adjusted write values, applies power tracking, clamps each byte, and writes path A/B TX-AGC registers. RF config sets one or two total RF paths from `rtlphy->rf_type`, prepares the RF serial interface, loads RF parameter tables with `rtl88e_phy_config_rf_with_headerfile()`, restores interface state, and fails on table-load errors.

## Dependencies

It includes `wifi.h`, `reg.h`, `def.h`, `phy.h`, `rf.h`, and `dm.h`. Hardware access is through rtlwifi helpers such as `rtl_set_rfreg()`, `rtl_set_bbreg()`, `rtl_get_bbreg()`, and Realtek debug macros. Power tracking depends on `rtl88e_dm_txpower_track_adjust()`.

## Integration Points

`sw.c` exposes PHY/RF operations through `rtl_hal_ops` callbacks indirectly via the PHY layer. PHY channel switching and bandwidth changes call these routines to reprogram radio state. Efuse parsing supplies regulatory and per-channel limits. Dynamic-management code changes the high-power level consumed here.

## Risks

Regulatory case handling is dense and uses packed byte arithmetic; overflow, underflow, or wrong channel indexing can produce invalid transmit power. Path B values are computed even on a nominal 1T device in several paths, so callers must match hardware path availability. Hardware writes are immediate, and incorrect masks or calibration state can reduce range or violate power limits.

## Test/Build Signals

Build signals are successful compilation with RF/PHY symbols resolved. Runtime signals include successful RF table load during probe, stable channel/bandwidth changes, expected TX power per channel, no `"Radio[%d] Fail"` logs, and working scan/association across 20 MHz and 20/40 MHz modes. Hardware or RF test equipment is needed for power-limit validation.
