# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.c

## Purpose
This file implements RTL8723BE RF6052 radio setup and transmit-power programming. It configures RF bandwidth, CCK and OFDM/MCS power tables, regulatory offsets, dynamic power tracking adjustments, and RF path initialization from header-table data.

## Important APIs/Data Structures
- Public functions: `rtl8723be_phy_rf6052_set_bandwidth`, `rtl8723be_phy_rf6052_set_cck_txpower`, `rtl8723be_phy_rf6052_set_ofdm_txpower`, and `rtl8723be_phy_rf6052_config`.
- Internal helpers compute OFDM/MCS bases, regulatory write values, clamp per-byte power values to `RF6052_MAX_TX_PWR`, and write BB TX AGC registers.
- Uses `struct rtl_priv`, `struct rtl_phy`, `struct rtl_mac`, and `struct rtl_efuse` for current bandwidth, RF path count, EEPROM regulatory mode, channel power groups, dynamic management state, and scan state.
- Uses BB/RF accessors `rtl_set_bbreg`, `rtl_get_bbreg`, and `rtl_set_rfreg`.

## Control Flow
Bandwidth programming updates `rtlphy->rfreg_chnlval[0]` and writes `RF_CHNLBW` for path A. CCK power setup builds path-specific 32-bit AGC values from per-path power levels, scan mode, EEPROM regulatory mode, and thermal tracking, clamps each byte, then writes CCK TX AGC registers. OFDM setup computes OFDM and MCS base values, derives six register write groups under the selected regulatory policy, applies dynamic high-power reductions and txpower tracking, then writes paired path A/B OFDM/MCS TX AGC registers. RF configuration chooses one or two RF paths based on `rtlphy->rf_type`, enables RF environment access, loads RF tables with `rtl8723be_phy_config_rf_with_headerfile`, and restores original RF interface state.

## Dependencies
- Includes rtlwifi core headers plus `reg.h`, `def.h`, `phy.h`, `rf.h`, and `dm.h`.
- Requires table-loading support from `rtl8723be_phy_config_rf_with_headerfile`.
- Uses constants from PHY/RF definitions, including `RF90_PATH_*`, `RF_CHNLBW`, `RTXAGC_*`, `MASK*`, `BRFSI_RFENV`, and regulatory fields from EFUSE state.
- Calls `rtl8723be_dm_txpower_track_adjust` for thermal/dynamic power compensation.

## Integration Points
- Exposed through HAL ops in `rtl8723be/sw.c` via RF register access and PHY channel/bandwidth operations.
- Called during hardware/PHY initialization, channel changes, and transmit-power recalculation.
- Consumes calibration and regulatory data populated by EFUSE/EEPROM parsing.
- Writes BB/RF registers that descriptor TX rates and MAC channel configuration rely on.

## Risks
- Regulatory mode handling is byte-packed and channel-indexed; off-by-one channel use can select wrong customer limits.
- The code subtracts dynamic high-power offsets from unsigned `u32` values, so underflow must be prevented by valid power baselines.
- RF path B values are still computed in several places even when the device is configured as 1T1R; consumers must ensure path count and register availability match hardware.
- CCK path-B offset construction uses shifted packed bytes and must match the vendor register layout exactly.

## Test/Build Signals
- Build signal: exported prototypes in `rf.h` must match these definitions and all referenced PHY/RF constants must resolve.
- Runtime signal: RF table loading returns true, channel bandwidth changes work, and TX power logs show sane values below `0x3f`.
- Hardware signal: association stability, expected RSSI/throughput, regulatory-compliant output power, and absence of RF initialization failure logs.
