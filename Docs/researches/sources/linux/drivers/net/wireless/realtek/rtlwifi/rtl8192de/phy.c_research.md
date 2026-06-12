# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/phy.c

## Purpose
`phy.c` is the RTL8192DE PHY control implementation for PCI devices. It owns direct BB register access, MAC/BB/RF table programming, bandwidth changes, band switching, channel switching, RF power transitions, IQ calibration, LC calibration, and BB/RF reconfiguration for single-MAC/single-PHY and dual-MAC/dual-PHY modes.

## Important APIs and Data Structures
The exported entry points are `rtl92d_phy_query_bb_reg()`, `rtl92d_phy_set_bb_reg()`, `rtl92d_phy_mac_config()`, `rtl92d_phy_bb_config()`, `rtl92d_phy_rf_config()`, `rtl92d_phy_config_rf_with_headerfile()`, `rtl92d_phy_set_bw_mode()`, `rtl92d_phy_sw_chnl()`, `rtl92d_phy_set_rf_power_state()`, `rtl92d_phy_set_poweron()`, `rtl92d_phy_check_poweroff()`, `rtl92d_phy_lc_calibrate()`, `rtl92d_phy_iq_calibrate()`, `rtl92d_phy_reload_iqk_setting()`, and `rtl92d_update_bbrf_configuration()`. Static RF parameter tables map 2.4 GHz and 5 GHz channels to synthesizer, IMR, internal-PA, and curve-index settings. `struct swchnlcmd` command arrays drive staged channel switching. Runtime state is mostly carried in `struct rtl_priv`, `struct rtl_hal`, `struct rtl_phy`, `struct rtl_efuse`, `struct rtl_ps_ctl`, and PCI queue structures.

## Control Flow
Initialization flows through `rtl92d_phy_mac_config()`, `rtl92d_phy_bb_config()`, and `rtl92d_phy_rf_config()`. BB config enables clocks and RF control bits, loads the PHY register table, optionally stores power-index offsets from the PG table, and loads the right AGC table for MAC index and band. RF config delegates to `rf.c` and calls back into `rtl92d_phy_config_rf_with_headerfile()` to write radio table arrays.

Runtime channel changes enter `rtl92d_phy_sw_chnl()`, guard against concurrent bandwidth or LCK operations, switch wireless band if needed, validate 2G/5G channel consistency, and execute a small staged command sequence. RF write commands update `rfreg_chnlval`, reload IMR settings, switch RF-specific channel parameters, and reload IQK results. Bandwidth changes enter `rtl92d_phy_set_bw_mode()`, update MAC bandwidth registers, BB RF mode fields, sideband fields, and then ask the RF6052 helper to set RF bandwidth.

Calibration is retry-based. IQK takes up to three measurements, compares similarity, fills path A/B IQK matrices, and caches per-channel results. LCK waits for scan activity to finish, blocks TX as needed, drives RF LC calibration, captures curve-count values, computes curve indexes, restores original state, and reloads LCK settings.

## Dependencies
This file includes rtlwifi core, PCI, power-save, and shared RTL8192D register/definition/DM/PHY/RF headers, plus local `phy.h`, `rf.h`, `dm.h`, `table.h`, `sw.h`, and `hw.h`. It depends heavily on register helpers such as `rtl_read_*`, `rtl_write_*`, `rtl_set_bbreg()`, `rtl_get_bbreg()`, `rtl_set_rfreg()`, and `rtl_get_rfreg()`, and on table arrays declared in `table.h`.

## Integration Points
`sw.c` exposes these functions through `rtl_hal_ops` as the driver's BB/RF register accessors, channel switcher, bandwidth setter, RF power-state setter, and calibration callbacks. `rf.c` uses the RF table loading API during RF6052 setup. `trx.c` observes `current_bandtype` configured here when selecting legal rates. Dual-MAC paths integrate with `globalmutex_power` and DBI access to touch the other PHY when the companion MAC is off.

## Risks
The file is register-sequence sensitive: small ordering, delay, or mask mistakes can break bring-up, calibration, or band changes. Dual-MAC DBI paths depend on `during_mac1init_radioa` and `during_mac0init_radiob` flags being set and cleared correctly. Channel/band mismatch checks return early, so upstream state must be correct. IQK/LCK arrays are indexed by channel-derived values, making validation of legal channels important. RF sleep waits on TX rings, so queue accounting or PCI power-state mistakes can cause long waits or sleep with pending traffic.

## Test and Build Signals
Build coverage should compile this file with the RTL8192DE PCI driver and catch missing prototypes, table symbols, register constants, and enum mismatches. Runtime signals are successful firmware/hardware initialization, clean channel scans across 2.4 GHz and 5 GHz, stable association after bandwidth changes, no `WARN_ONCE` channel/band warnings, and debug traces showing IQK/LCK completion without RF timeout messages.
