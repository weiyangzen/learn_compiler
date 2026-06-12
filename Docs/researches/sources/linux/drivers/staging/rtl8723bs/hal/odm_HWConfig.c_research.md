# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_HWConfig.c

## Purpose
`odm_HWConfig.c` parses RX PHY status reports into ODM signal metrics and dispatches generated RF/BB configuration arrays for RTL8723B.

## Important APIs/Data Structures
- Signal helpers: `odm_signal_scale_mapping()`, `odm_query_rx_pwr_percentage()`, `odm_evm_db_to_percentage()`, and `odm_cck_rssi()`.
- RX status path: `odm_phy_status_query()`, `odm_rx_phy_status_parsing()`, and `odm_Process_RSSIForDM()`.
- Configuration dispatch: `ODM_ConfigRFWithHeaderFile()`, `ODM_ConfigRFWithTxPwrTrackHeaderFile()`, and `ODM_ConfigBBWithHeaderFile()`.
- Uses `struct phy_status_rpt_8192cd_t`, `struct odm_phy_info`, and `struct odm_packet_info`.

## Control Flow
For each received packet, `odm_phy_status_query()` parses the raw PHY status buffer. CCK packets use the CCK AGC report to derive RSSI/PWDB and signal quality. OFDM/HT packets iterate enabled RF paths, convert path gain to dBm/percent, compute PWDB, EVM, SNR, and pass CFO tails to CFO tracking. Then, unless RSSI test mode is active, the RSSI smoothing path updates per-station CCK/OFDM/PWDB averages for packets matching the BSSID and destined to self or beacons. Configuration dispatch functions call the generated `ODM_ReadAndConfig_MP_8723B_*` functions based on config type.

## Dependencies
The file depends on `odm_precomp.h`, generated hardware image readers from `HalHWImg8723B_*`, `struct sta_info.rssi_stat`, RF path constants, descriptor rate constants, and CFO parsing from `odm_CfoTracking.c`.

## Integration Points
The RX path calls `odm_phy_status_query()` to keep station RSSI and ODM debug counters current. `odm.c` consumes RSSI values for DIG, RA, CFO, and EDCA decisions. PHY/RF initialization calls the config dispatchers to apply MAC/BB/RF tables and TX power tables.

## Risks
`phy_status` is cast directly to a hardware report struct, so layout and endianness must match hardware. Signal scaling is SDIO-specific; unsupported interfaces return zero/default mappings. RSSI smoothing skips packets with invalid station IDs, unmatched BSSID, and non-self/non-beacon traffic, so incorrect packet metadata can starve ODM of RSSI updates.

## Test/Build Signals
Build requires generated `ODM_ReadAndConfig_MP_8723B_*` symbols and the PHY report struct. Runtime checks should include CCK and OFDM RSSI parsing, EVM/SNR population, CFO packet counter updates, station RSSI smoothing, and successful BB/RF config dispatch during chip initialization.
