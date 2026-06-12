# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/dm.c

## Purpose
This file implements PCI RTL8192DE-specific dynamic-management initialization and watchdog orchestration on top of RTL8192D common DM helpers.

## Important APIs/Data Structures
Exports within the driver are `rtl92de_dm_init` and `rtl92de_dm_watchdog`. Static helpers initialize and update dynamic TX power and report PWDB/RSSI to firmware. It uses `struct rtl_dm`, `struct rtl_phy`, `struct rtl_hal`, `struct rtl_mac`, `struct rtl_ps_ctl`, and DM constants from `dm_common.h`.

## Control Flow
Initialization selects driver-controlled DM, initializes DIG with a starting gain, sets DIG min/max false-alarm thresholds, enables dynamic TX power, EDCA turbo, rate adaptive masks, and thermal tracking. Watchdog flow exits unless RF is on, firmware power-save conditions are acceptable, and RF change is not in progress. When active, it reports PWDB, updates false alarms, computes minimum RSSI, runs DIG, updates dynamic TX power, and checks EDCA turbo.

## Dependencies
It includes rtlwifi common headers, RTL8192D common register/definition/DM/PHY/FW headers, and PCI-specific `phy.h`/`dm.h`. It calls `rtl92d_phy_set_txpower_level`, `rtl92d_fill_h2c_cmd`, and multiple common DM routines.

## Integration Points
`rtl92de_hw_init` calls `rtl92de_dm_init` after hardware, firmware, RF, and security setup. The rtlwifi watchdog path calls `rtl92de_dm_watchdog` periodically. RX statistics from `trx_common.c` feed `undec_sm_pwdb` and dynamic TX power decisions.

## Risks
Thermal tracking is initialized but periodic thermal checks are commented out in the watchdog, so behavior depends on other call sites if any. Dynamic TX power thresholds differ by band and rely on current RSSI/PWDB validity. The watchdog has placeholder local firmware power-save variables set to always allow operation, which may not fully prevent firmware/driver IO races.

## Test/Build Signals
Build validates common DM prototypes and PCI-specific headers. Runtime signals include stable periodic watchdog logs, correct DIG behavior, EDCA switching, RSSI reporting H2C commands, and TX power changes only when near-field thresholds are crossed.
