# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/dm.c

## Purpose
This file implements RTL8192EE dynamic management. It periodically reads false-alarm/RSSI/CFO counters and adjusts initial gain, CCK CCA threshold, EDCA turbo state, EDCCA/adaptivity, primary CCA, crystal cap/CFO tracking, transmit power tracking state, and rate-adaptive masks.

## Important APIs/Data Structures
- Public entry points: `rtl92ee_dm_init()`, `rtl92ee_dm_watchdog()`, `rtl92ee_dm_write_cck_cca_thres()`, `rtl92ee_dm_write_dig()`, `rtl92ee_dm_init_edca_turbo()`, `rtl92ee_dm_init_rate_adaptive_mask()`, and `rtl92ee_dm_dynamic_arfb_select()`.
- Key rtlwifi state includes `struct rtl_priv`, `struct rtl_dm`, `struct dig_t`, `struct false_alarm_statistics`, `struct dynamic_primary_cca`, `struct rate_adaptive`, `struct rtl_mac`, and `struct rtl_ps_ctl`.
- Register constants and thresholds are defined in `dm.h`, while rates come from `def.h`.

## Control Flow
`rtl92ee_dm_init()` sets driver-controlled DM mode, initializes DIG from current IGI, configures rate-adaptive state, primary CCA, EDCA turbo, TX power tracking defaults, and dynamic ATC/CFO state.

`rtl92ee_dm_watchdog()` is the periodic runtime orchestrator. After checking RF power, firmware power-save status, and P2P power-save constraints under `rf_ps_lock`, it updates station-count context, samples false-alarm counters, reports RSSI to firmware/registers, adjusts DIG, runs adaptivity/EDCCA, updates CCK packet-detection threshold, refreshes rate masks, adjusts EDCA turbo, updates ATC/CFO, and runs primary CCA detection.

Specific routines use hardware counters and link state to drive policy. DIG bounds IGI by RSSI and false-alarm thresholds. RSSI monitor sends `H2C_92E_RSSI_REPORT` when firmware rate masking is active. Rate adaptation changes the station rate table when RSSI crosses hysteresis thresholds. Dynamic ARFB writes fallback-rate registers based on firmware C2H RA collision reports.

## Dependencies
- Includes rtlwifi Wi-Fi/base/PCI/core headers and local `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, and `trx.h`.
- Calls firmware H2C API `rtl92ee_fill_h2c_cmd()` from `fw.c`.
- Uses common rtlwifi helpers for BB/MAC register reads/writes, station lookup, debug logging, and lock-protected station lists.

## Integration Points
- `rtl92ee_dm_watchdog()` is intended to be wired into HAL watchdog operations by the RTL8192EE software registration file.
- `fw.c` calls `rtl92ee_dm_dynamic_arfb_select()` through `rtl92ee_c2h_ra_report_handler()` after C2H RA reports.
- DIG and rate-mask state influences TX descriptor/rate behavior through shared `rtlpriv->dm` and `rtlpriv->ra` structures.

## Risks
- Many routines read/write hardware registers directly, so threshold or bit-mask mistakes can degrade RF sensitivity or throughput.
- `rtl92ee_dm_check_edca_turbo()` uses static previous TX/RX counters, which are shared across calls and may be problematic if multiple devices are active.
- H2C RSSI reporting occurs while iterating station entries; firmware command congestion or lock interaction needs care.
- CFO/crystal-cap adjustment includes signed arithmetic and bounds clamping; incorrect values can destabilize frequency tracking.

## Test/Build Signals
- Build signal: all register constants, H2C IDs, and rtlwifi structures must resolve in the RTL8192EE module.
- Runtime signals include stable RSSI reporting, changing IGI under varying false-alarm conditions, EDCA turbo toggling with traffic mix, no watchdog activity while RF is off, and rate-table updates on RSSI transitions.
- Hardware tests should include station, AP/adhoc/mesh modes, 20/40 MHz operation, Bluetooth coexistence enabled/disabled, and power-save transitions.
