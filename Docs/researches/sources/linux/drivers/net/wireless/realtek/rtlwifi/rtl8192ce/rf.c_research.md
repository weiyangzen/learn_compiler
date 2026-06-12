# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/rf.c

## Purpose
This file implements RTL8192CE RF6052 radio programming. It sets RF bandwidth, programs CCK and OFDM/HT transmit power, applies regulatory and customer power limits, and configures RF paths from table data.

## Important APIs/Data Structures
Public APIs are `rtl92ce_phy_rf6052_set_bandwidth`, `rtl92ce_phy_rf6052_set_cck_txpower`, `rtl92ce_phy_rf6052_set_ofdm_txpower`, and `rtl92ce_phy_rf6052_config`. Internal helpers include `rtl92c_phy_get_power_base`, `_rtl92c_get_txpower_writeval_by_regulatory`, `_rtl92c_write_ofdm_power_reg`, and `_rtl92ce_phy_rf6052_config_parafile`.

The code uses `rtlphy->rfreg_chnlval`, `rtlphy->mcs_offset`, `rtlphy->pwrgroup_cnt`, `rtlphy->num_total_rfpath`, EFUSE tx-power/regulatory fields, and per-path `struct bb_reg_def`.

## Control Flow
Bandwidth programming updates cached `RF_CHNLBW` values and writes RF path A with 20 MHz or 20/40 MHz bits. CCK tx power builds per-path packed AGC values from requested power levels, handles scan mode and regulatory mode 0 offsets, clamps each byte to `RF6052_MAX_TX_PWR`, then writes CCK AGC BB registers.

OFDM/HT tx power first calculates OFDM and MCS base values from EFUSE power levels and per-channel differentials. For each of six rate groups, regulatory mode selects how `rtlphy->mcs_offset` and EFUSE customer limits are combined with base power. BT high-power levels can subtract additional packed offsets. The final values are clamped per byte and written to path A/B AGC registers, with extra byte writes for high MCS fallback power.

RF configuration chooses one or two RF paths from `rtlphy->rf_type`, enables RF environment bits per path, programs 3-wire address/data length, dispatches to the table loader in `phy.c`, restores RF environment state, and aborts on table-load failure.

## Dependencies
The file depends on `reg.h`, `def.h`, `phy.h`, `rf.h`, and `dm.h`. It calls `rtl_set_rfreg`, `rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_write_byte`, and the table-loader callback `rtl92c_phy_config_rf_with_headerfile`. Regulatory behavior depends on EFUSE parsing in `hw.c` and dynamic tx-power state from DM code.

## Integration Points
`sw.c` registers RF6052 operations in `rtl_hal_ops`. Common PHY code calls these callbacks when setting channel transmit power and RF config. `phy.c` calls the bandwidth setter after updating MAC/BB width state. `hw.c` calls RF config during hardware init and later relies on these tx-power functions through dynamic management and channel changes.

## Risks
Transmit-power calculation combines EFUSE data, regulatory mode, channel, bandwidth, RF type, dynamic power level, and BT coexistence; mistakes can violate regulatory limits or reduce connectivity. Many writes pack four per-rate values into one 32-bit word, so byte order and masks are critical. `rtl92ce_phy_rf6052_set_bandwidth` only writes path A directly, relying on other flows for path B state. RF table failure aborts initialization but only after partial path setup.

## Test/Build Signals
Build coverage comes from `rf.o` linked with `phy.o` and `table.o`. Runtime signals include correct tx-power debug output, successful RF table load, stable RSSI/throughput across channels and bandwidths, no over-limit tx-power values, and correct behavior under scan, BT coexistence, and near-field dynamic power changes.
