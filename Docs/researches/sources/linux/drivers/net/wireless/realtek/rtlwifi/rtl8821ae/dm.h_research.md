# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.h

## Purpose

`dm.h` is the public header for RTL8821AE/RTL8812AE dynamic-management support. It centralizes register aliases, dynamic-management thresholds, RF-path constants, table sizes, small enums, bit masks, RSSI helper macros, and function prototypes consumed by the rest of the driver. The header is not an implementation file; its role is to define the contract used by `dm.c` and other RTL8821AE modules that need to initialize DM, run watchdog adaptation, adjust transmit power, update rate state, and interact with antenna/descriptor logic.

## Important APIs and Data Structures

- Antenna constants define main/auxiliary antenna IDs and CG TRX/CGCS mappings: `MAIN_ANT`, `AUX_ANT`, `MAIN_ANT_CG_TRX`, `AUX_ANT_CG_TRX`, `MAIN_ANT_CGCS_RX`, and `AUX_ANT_CGCS_RX`.
- Register aliases cover RF, BB, and MAC pages used by dynamic management. Examples include RF thermal/channel registers (`DM_REG_T_METER_88E_11N`, `DM_REG_CHNBW_11N`), BB gain and false-alarm registers (`DM_REG_IGI_A_11AC`, `DM_REG_IGI_B_11AC`, `DM_REG_OFDM_FA_*`, `DM_REG_CCK_*`), TXAGC/IQK registers, and MAC EDCA/RSSI registers such as `DM_REG_EDCA_BE_11N` and `DM_REG_RSSI_MONITOR_11N`.
- DIG and table-size constants include `TXSCALE_TABLE_SIZE`, `OFDM_TABLE_LENGTH`, `CCK_TABLE_LENGTH`, `OFDM_TABLE_SIZE`, `CCK_TABLE_SIZE`, `DM_DIG_FA_TH0`, `DM_DIG_FA_TH1`, `DM_DIG_FA_TH2`, `DM_DIG_FA_UPPER`, and `DM_DIG_FA_LOWER`.
- Rate adaptation and power thresholds include `DM_RATR_STA_INIT`, `DM_RATR_STA_HIGH`, `DM_RATR_STA_MIDDLE`, `DM_RATR_STA_LOW`, `TX_POWER_NEAR_FIELD_THRESH_LVL*`, `TXPWRTRACK_MAX_IDX`, `TXPWR_TRACK_TABLE_SIZE`, `MAX_PATH_NUM_8812A`, and `MAX_PATH_NUM_8821A`.
- Dynamic ATC/CFO constants include `ATC_STATUS_OFF`, `ATC_STATUS_ON`, `CFO_THRESHOLD_XTAL`, and `CFO_THRESHOLD_ATC`.
- Enums define small state spaces: `enum FAT_STATE`, `enum tag_dynamic_init_gain_operation_type_definition`, `enum dm_1r_cca_e`, `enum dm_rf_e`, `enum dm_sw_ant_switch_e`, and `enum pwr_track_control_method`.
- Bluetooth RSSI state masks are defined with `BIT_OFFSET_LEN_MASK_32()`, and `GET_UNDECORATED_AVERAGE_RSSI(_priv)` selects RSSI from `entry_min_undec_sm_pwdb` for adhoc mode or `undec_sm_pwdb` otherwise.
- Public prototypes expose DM lifecycle, watchdog, DIG/CCA writes, EDCA/rate initialization, transmit-power tracking, hardware-rate conversion, C2H-driven rate update, and antenna TX descriptor selection.

## Control Flow

The header shapes the control flow implemented in `dm.c`. A typical consumer calls `rtl8821ae_dm_init()` during device setup, then periodically calls `rtl8821ae_dm_watchdog()` while the interface is alive. The watchdog internally uses the constants and prototypes for false-alarm thresholds, RSSI thresholds, rate-mask states, EDCA values, CCK CCA thresholds, ATC status, and thermal tracking table sizes.

Transmit-power control is represented as a staged contract. `rtl8821ae_dm_initialize_txpower_tracking_thermalmeter()` seeds baseline thermal and swing state, `rtl8821ae_dm_check_txpower_tracking_thermalmeter()` triggers or consumes thermal-meter readings, chip-specific callbacks (`rtl8812ae_dm_txpower_tracking_callback_thermalmeter()` and `rtl8821ae_dm_txpower_tracking_callback_thermalmeter()`) compute updated indexes, and chip-specific setters (`rtl8812ae_dm_txpwr_track_set_pwr()` and `rtl8821ae_dm_txpwr_track_set_pwr()`) apply `enum pwr_track_control_method` decisions.

Rate control is represented by `rtl8821ae_dm_init_rate_adaptive_mask()`, `rtl8821ae_dm_update_init_rate()`, and `rtl8821ae_hw_rate_to_mrate()`. Firmware C2H rate reports can update the current rate, which then feeds thermal tracking limits.

## Dependencies

`dm.h` assumes Linux kernel bit macros such as `BIT()` and `GENMASK()` are already available through included parent headers. It also depends on driver-wide types including `struct ieee80211_hw`, `struct rtl_priv`, mac80211 mode constants such as `NL80211_IFTYPE_ADHOC`, RF path constants such as `RF90_PATH_A`, and the bit helper `BIT_OFFSET_LEN_MASK_32()`.

The header itself has no includes, so include order matters. Files including it must already provide the common rtlwifi and mac80211 type definitions. The declarations also depend on `enum pwr_track_control_method` being visible to callers that invoke the chip-specific TX power setters.

## Integration Points

- `dm.c` is the main implementation of this header's public API.
- `fw.c` indirectly integrates with this header by calling `rtl8821ae_dm_update_init_rate()` via the C2H RA report handler and by including `dm.h`.
- PHY code is expected to call TX-power tracking helpers and provide calibration helpers used by the implementations.
- TX paths can call `rtl8821ae_dm_set_tx_ant_by_tx_info()` before handing descriptors to hardware.
- Driver initialization and watchdog infrastructure depend on `rtl8821ae_dm_init()` and `rtl8821ae_dm_watchdog()`.

## Risks

- The header exposes many raw register addresses. Mistyped aliases or reuse across 11n/11ac variants can silently write the wrong BB/RF/MAC field.
- Some names contain historical or misspelled identifiers such as `DEFUALT`, which should be preserved for compatibility but can confuse new callers.
- `ATC_STATUS_OFF` is commented as enable and `ATC_STATUS_ON` as disable, so boolean-style interpretation is easy to invert.
- The header declares `rtl8821ae_dm_ant_sel_statistics()` and `rtl8821ae_dm_fast_antenna_training_callback()`, but the listed `dm.c` does not define them. Build success depends on definitions elsewhere or no references after dead-code elimination.
- `GET_UNDECORATED_AVERAGE_RSSI()` casts its argument to `struct rtl_priv *` and reaches into nested state. It is convenient but type-unsafe and can evaluate incorrectly if passed anything other than a compatible pointer.
- The register/table constants are tightly coupled to array lengths in `dm.c`, but no static assertions are present in this header to enforce those relationships.

## Test and Build Signals

Header validation is mostly compile-time. Building users of `dm.h` should confirm that include ordering provides all required kernel and driver types, that every declared symbol is defined exactly once, and that enum values match implementation switch statements. Runtime validation should focus on behavior behind the exported APIs: watchdog operation, DIG register writes, rate-mask transitions, EDCA updates, thermal compensation on RTL8821AE and RTL8812AE, and antenna descriptor selection when antenna diversity is enabled.
