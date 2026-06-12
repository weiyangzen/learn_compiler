# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.c

## Purpose
This file implements shared RF6052 radio helpers for RTL8192D bandwidth and transmit-power programming.

## Important APIs/Data Structures
Exports include `rtl92d_phy_rf6052_set_bandwidth`, `rtl92d_phy_rf6052_set_cck_txpower`, and `rtl92d_phy_rf6052_set_ofdm_txpower`. Static helpers compute OFDM/MCS power bases, regulatory write values, customer limits, and per-register writes. It uses EFUSE power arrays, `rtlphy->mcs_offset`, `rtlphy->rfreg_chnlval`, `rtlphy->current_chan_bw`, and RF path constants.

## Control Flow
Bandwidth flow updates RF channel bandwidth bits for each RF path. CCK TX power flow chooses scan or normal power values, applies regulatory offsets, clamps to `RF6052_MAX_TX_PWR`, and writes CCK TX AGC BB registers. OFDM flow builds OFDM and MCS base values, applies regulatory mode 0-3 behavior, writes six rate groups for path A/B, and updates companion byte registers for the upper MCS groups.

## Dependencies
It depends on rtlwifi core, RTL8192D definitions/registers, `phy_common.h`, and `rf_common.h`. It uses channel-group helper `rtl92d_phy_get_chnlgroup_bypg` and register IO helpers.

## Integration Points
`phy_common.c` calls these routines from `rtl92d_phy_set_txpower_level` and channel bandwidth code. Hardware initialization and dynamic TX power tracking indirectly rely on them to apply EFUSE and thermal-derived power indexes.

## Risks
Transmit-power code is regulatory and hardware sensitive. The path-specific byte packing and offset selection can easily produce wrong power for specific rates, RF paths, channels, or bandwidths. Scan mode forces high placeholder values unless regulatory mode disables that behavior. Clamping prevents overflow but may hide bad upstream power indexes.

## Test/Build Signals
Build validates register and EFUSE symbols. Runtime validation requires measuring or observing stable TX behavior across 2.4/5 GHz, 20/40 MHz bandwidths, scan versus connected states, and all regulatory modes supported by EFUSE.
