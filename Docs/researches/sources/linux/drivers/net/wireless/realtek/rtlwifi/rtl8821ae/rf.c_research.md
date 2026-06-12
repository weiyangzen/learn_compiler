# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/rf.c

## Purpose
`rf.c` implements RTL8821AE/RTL8812AE RF6052 radio configuration and transmit-power programming. It adjusts RF bandwidth, computes CCK/OFDM/MCS power register values from EFUSE/regulatory data, applies dynamic thermal tracking offsets, and loads per-radio-path RF parameter tables.

## Important APIs/data structures
- Public RF operations:
  - `rtl8821ae_phy_rf6052_set_bandwidth()`
  - `rtl8821ae_phy_rf6052_set_cck_txpower()`
  - `rtl8821ae_phy_rf6052_set_ofdm_txpower()`
  - `rtl8821ae_phy_rf6052_config()`
- Internal helpers:
  - `_rtl8821ae_phy_rf6052_config_parafile()`
  - `rtl8821ae_phy_get_power_base()`
  - `get_txpower_writeval_by_regulatory()`
  - `_rtl8821ae_write_ofdm_power_reg()`
- Key state:
  - `struct rtl_phy`: channel bandwidth, RF path count, MCS original power offsets, power-group count.
  - `struct rtl_efuse`: EEPROM regulatory mode and per-channel power limits/differences.
  - `struct rtl_dm`: dynamic high-power state and TX power tracking input.

## Control flow
- Bandwidth setting writes RF register `RF_CHNLBW` bits 11:10 for paths A and B, mapping 20 MHz to `3`, 40 MHz to `1`, and 80 MHz to `0`.
- CCK power setup builds four-byte AGC words for RF paths A/B from caller power levels. During scanning it may force maximum values unless regulatory mode disables turbo scan. It clamps each byte to `RF6052_MAX_TX_PWR`, applies `rtl8821ae_dm_txpower_track_adjust()`, then writes CCK AGC BB registers.
- OFDM/MCS power setup first constructs OFDM and MCS base values from caller power arrays and current bandwidth. For each of six OFDM/MCS register groups, it computes regulatory write values, applies thermal tracking, clamps each byte, and writes path-specific AGC BB registers.
- Regulatory mode handling selects one of the Realtek performance, Realtek regulatory, better regulatory, or customer-limit paths. Customer-limit mode derives per-byte limits from EFUSE channel-group tables.
- RF configuration chooses one or two total RF paths from `rtlphy->rf_type`, then loads RF parameter tables for each active path. The selected loader depends on `rtlhal->hw_type`, using RTL8812AE or RTL8821AE header-table loaders.

## Dependencies
- Core rtlwifi abstractions from `../wifi.h`.
- RTL8821AE register, PHY, RF, and dynamic-management headers.
- Hardware accessors `rtl_set_rfreg()` and `rtl_set_bbreg()`.
- Table-loading functions declared outside this file, such as `rtl8821ae_phy_config_rf_with_headerfile()` and `rtl8812ae_phy_config_rf_with_headerfile()`.
- Dynamic power tracking from `rtl8821ae_dm_txpower_track_adjust()`.

## Integration points
- Called by PHY channel/bandwidth and transmit-power programming paths.
- `rtl8821ae_phy_rf6052_config()` is part of radio initialization and bridges hardware type selection to table-driven RF setup.
- Consumes EFUSE-derived regulatory and per-channel power data populated during EEPROM/EFUSE parsing.
- Emits debug output under PHY TX power and init components.

## Risks
- Power values are packed as four independent bytes inside `u32` words. Incorrect shifts or clamp ordering can overdrive or underdrive individual rates.
- Regulatory mode `3` indexes channel arrays using `channel - 1`; callers must provide valid 1-based channel numbers.
- Dynamic TX high-power subtraction can underflow unsigned `writeval` if applied to unexpectedly low values.
- RF path B is written by bandwidth and power routines even when some hardware may operate as 1T1R; active path count is only used in the configuration-table loader.
- Incorrect hardware-type detection would load the wrong RF table for RTL8812AE versus RTL8821AE.

## Test/build signals
- Build coverage requires this file to compile with `rtl8821ae` PHY/DM symbols and register definitions.
- Runtime signals include successful RF table load messages, absence of `"Radio[%d] Fail!!"`, and correct BB/RF register writes during bandwidth/channel changes.
- TX power behavior can be observed through `PHY_TXPWR` debug logs and rate/power compliance tests across 20/40/80 MHz modes and regulatory modes.
