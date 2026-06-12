# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/rf.c

## Purpose
This file implements RF6052 radio programming for RTL8192CU. It handles RF bandwidth switching, CCK and OFDM/MCS TX power calculation, regulatory power adjustment, power-register writes, and RF path configuration from table data.

## Important APIs/Data Structures
Public APIs are `rtl92cu_phy_rf6052_set_bandwidth`, `rtl92cu_phy_rf6052_set_cck_txpower`, `rtl92cu_phy_rf6052_set_ofdm_txpower`, and `rtl92cu_phy_rf6052_config`. Important helpers include `rtl92c_phy_get_power_base`, `_rtl92c_get_txpower_writeval_by_regulatory`, `_rtl92c_write_ofdm_power_reg`, and `_rtl92c_phy_rf6052_config_parafile`.

## Control Flow
Bandwidth programming updates RF channel/bandwidth register cached values. CCK power setup builds per-path AGC words, applies scanning and dynamic high-power limits, clamps bytes to `RF6052_MAX_TX_PWR`, and writes CCK AGC registers. OFDM power setup computes base power, applies EEPROM regulatory modes and customer limits per channel/group, then writes six OFDM/MCS register groups per RF path. RF config enables the RF serial interface, loads path-specific header tables, restores interface bits, and aborts on table load failure.

## Dependencies
The file depends on rtlwifi state, CU register/definition/PHY/RF/DM headers, efuse power tables, BB/RF register helpers, and PHY parameter tables selected by `hw.c`.

## Integration Points
`phy.c` calls bandwidth and RF config functions. `hw.c` triggers RF6052 config during initialization. `sw.c` registers RF6052 config and TX power callbacks in the HAL ops table. Dynamic TX power from `dm.c` feeds into the write-value calculation.

## Risks
TX power math combines efuse values, regulatory mode, bandwidth, channel group, RF path, and dynamic high-power state; mistakes can violate power limits or reduce performance. Underflow is possible when subtracting BT high-power offsets if values are too small. Table lengths and RF path counts must match detected hardware.

## Test/Build Signals
Runtime signals include correct channel power programming for channels 1-14, CCK/OFDM TX throughput, regulatory-mode coverage, high-power level transitions, and successful RF table loading for 1T and 2T devices.
