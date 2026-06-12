# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/phy.c

## Purpose
`phy.c` implements RTL8192EE PHY, baseband, RF register access, table-driven MAC/BB/RF programming, transmit-power calculation, channel/bandwidth switching, scan-time dynamic-management pause/restore, IQ calibration, LC calibration, antenna path switching, and RF power-state transitions.

## Important APIs/Data Structures
- Register accessors: `rtl92ee_phy_query_bb_reg()`, `rtl92ee_phy_set_bb_reg()`, `rtl92ee_phy_query_rf_reg()`, and `rtl92ee_phy_set_rf_reg()`.
- Configuration entry points: `rtl92ee_phy_mac_config()`, `rtl92ee_phy_bb_config()`, `rtl92ee_phy_rf_config()`, and `rtl92ee_phy_config_rf_with_headerfile()`.
- Runtime controls: `rtl92ee_phy_set_txpower_level()`, `rtl92ee_phy_set_bw_mode()`, `rtl92ee_phy_sw_chnl()`, `rtl92ee_phy_scan_operation_backup()`, `rtl92ee_phy_set_io_cmd()`, and `rtl92ee_phy_set_rf_power_state()`.
- Calibration APIs: `rtl92ee_phy_iq_calibrate()` and `rtl92ee_phy_lc_calibrate()`.
- Internal data structures include `struct bb_reg_def`, `struct swchnlcmd`, `rtl_phy` calibration backups, `tx_power_by_rate_offset`, IQK result matrices, and EFUSE transmit-power tables.

## Control Flow
Initial PHY setup starts with `rtl92ee_phy_bb_config()`: RF/BB register definitions are initialized, baseband clocks and resets are enabled, PHY register tables are loaded from `table.h`, transmit-power-by-rate data is parsed and converted, AGC tables are loaded, and crystal-cap settings are applied. `rtl92ee_phy_rf_config()` delegates to the RF6052 setup in `rf.c`, which calls back into `rtl92ee_phy_config_rf_with_headerfile()` for path-specific radio tables.

BB/RF table loaders consume arrays from `table.h`, interpret sentinel addresses as delay commands or conditional branches, and apply matched register/value pairs based on board, interface, and platform conditions. RF register access is serialized by `rtlpriv->locks.rf_lock` and uses BB 3-wire/HSSI registers to read and write RF paths.

Runtime channel switching is command-table based: `rtl92ee_phy_sw_chnl()` starts a stage/step state machine, sets transmit power for the channel, then writes `RF_CHNLBW` for each RF path. Bandwidth switching updates MAC bandwidth registers, BB RF mode and sideband bits, then calls `rtl92ee_phy_rf6052_set_bandwidth()`.

Transmit power is calculated from EFUSE channel power bases, OFDM/HT/CCK bandwidth differences, and table-derived per-rate offsets, then written into per-rate TXAGC BB registers for path A and path B. IQ calibration tries up to three candidate runs, compares results within tolerance, fills path A/B IQK matrices, and stores restore data. LC calibration pauses TX or switches RF mode, toggles RF register 0x18 calibration, waits, then restores state.

## Dependencies
- Local headers: `reg.h`, `def.h`, `phy.h`, `rf.h`, `dm.h`, and `table.h`.
- Shared rtlwifi headers: `wifi.h`, `pci.h`, and `ps.h`.
- Depends on register constants and bit masks from `reg.h`, array data from `table.h`, RF bandwidth/configuration helpers from `rf.c`, and dynamic-management helpers from `dm.c`.
- Uses mac80211 channel-width and power-state types plus rtlwifi PCI queue state for RF-off waits.

## Integration Points
- Called by `hw.c` during hardware initialization after firmware download and during power-state changes, scanning, channel changes, and rate/power updates.
- Uses EFUSE transmit-power fields populated by `hw.c`'s EEPROM parser.
- Controls firmware-independent RF state but cooperates with rtlwifi power saving through `rtl_ps_enable_nic()` and `rtl_ps_disable_nic()`.
- Scan backup/restore adjusts DIG and CCK CCA thresholds through `rtl92ee_dm_write_dig()` and `rtl92ee_dm_write_cck_cca_thres()`.

## Risks
- Table parsing is sentinel-heavy; off-by-one errors or malformed arrays can skip configuration or read beyond intended pairs, though several loops guard `i < len - 2`.
- Transmit-power initialization has nested loops whose counters are not reset inside every level, so maintenance changes must be reviewed carefully against intended initialization coverage.
- RF and IQK calibration write many magic registers with timing dependencies; partial failures often only log and continue.
- `RT_CANNOT_IO(hw)` is hardcoded false, so sleep/unload IO rejection relies on surrounding checks rather than the macro.
- RF power-off waits on TX queues with bounded polling; queued packets can delay or compromise low-power transitions.

## Test/Build Signals
- Compile-time coverage checks table symbols, register masks, enum values, and prototypes from `phy.h`.
- Runtime diagnostics include `WARN_ONCE()` for invalid channels/rates and debug prints for failed BB/AGC/RF table writes, IQK success/failure, invalid IO commands, and RF sleep queue waits.
- Successful initialization is inferred when MAC, BB, AGC, RF, IQK, and LC programming paths complete without returning false from the configuration entry points.
