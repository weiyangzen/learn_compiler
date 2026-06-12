# Research: sources/linux/drivers/net/wireless/realtek/rtw88/phy.c

## Purpose

This file implements the shared PHY and RF logic for rtw88. It provides rate-section tables, PHY initialization, dynamic gain/adaptivity/rate/CFO/power tracking, RF register access, table parsing, transmit power by-rate and regulatory/SAR limit calculations, hardware table loading, and TX path diversity.

## Important APIs/Data Structures

- Exported rate arrays and maps include `rtw_cck_rates`, `rtw_ofdm_rates`, `rtw_ht_*_rates`, `rtw_vht_*_rates`, `rtw_rate_section`, and `rtw_rate_size`.
- PHY dynamic APIs include `rtw_phy_init`, `rtw_phy_dynamic_mechanism`, `rtw_phy_dig_write`, `rtw_phy_dig_reset`, `rtw_phy_dig_set_max_coverage`, `rtw_phy_set_edcca_th`, `rtw_phy_adaptivity_set_mode`, and `rtw_phy_parsing_cfo`.
- RF access APIs include `rtw_phy_read_rf`, `rtw_phy_read_rf_sipi`, `rtw_phy_write_rf_reg`, `rtw_phy_write_rf_reg_sipi`, and `rtw_phy_write_rf_reg_mix`.
- Table parsing/config APIs include `rtw_phy_setup_phy_cond`, `rtw_parse_tbl_phy_cond`, `rtw_parse_tbl_bb_pg`, `rtw_parse_tbl_txpwr_lmt`, `rtw_phy_cfg_mac`, `rtw_phy_cfg_agc`, `rtw_phy_cfg_bb`, `rtw_phy_cfg_rf`, and `rtw_phy_load_tables`.
- TX power APIs include `rtw_phy_init_tx_power`, `rtw_get_tx_power_params`, `rtw_phy_get_tx_power_index`, `rtw_phy_set_tx_power_level`, `rtw_phy_tx_power_by_rate_config`, and `rtw_phy_tx_power_limit_config`.
- Power tracking helpers include `rtw_phy_config_swing_table`, `rtw_phy_pwrtrack_avg`, `rtw_phy_pwrtrack_thermal_changed`, `rtw_phy_pwrtrack_get_delta`, `rtw_phy_pwrtrack_get_pwridx`, `rtw_phy_pwrtrack_need_lck`, and `rtw_phy_pwrtrack_need_iqk`.

## Control Flow

- `rtw_phy_init()` initializes false-alarm/IGI history, reads the initial DIG register, resets CCK packet detection state, marks IQK not done, and delegates adaptivity, CFO, and TX path diversity init to chip hooks or local state.
- `rtw_phy_dynamic_mechanism()` is called by the core watchdog. It updates RSSI/false-alarm/rate statistics, adjusts DIG, tunes CCK packet detection, updates firmware RA/PHY info and RRSR masks, performs TX path diversity, runs CFO/DPK/power tracking, and chooses firmware or driver adaptivity handling.
- DIG control compares false-alarm counts against linked/unlinked thresholds, clamps IGI by minimum RSSI and chip limits, records history for damping, and writes BB DIG registers when the target IGI changes.
- PHY table loading uses `struct rtw_table` parser callbacks. Conditional tables embed positive/negative branch markers; `rtw_parse_tbl_phy_cond()` matches them against `hal->phy_cond`/`phy_cond2` before invoking the table's config callback.
- TX power setup first stores by-rate offsets from BB power-group tables, stores regulatory power limits, fills missing regulatory domains from alternatives or worldwide defaults, cross-references HT/VHT 5 GHz limits, then normalizes limits by by-rate bases.
- Per-channel TX power calculation combines efuse base power, by-rate offset, regulatory power limit, thermal power-tracking remnant, optional DPD disable rate diff, and SAR limit, then clamps to chip maximum before programming chip-specific TX AGC registers.
- RF register access has direct and SIPI paths, validates RF path bounds, masks RF register width, and uses chip-specific read/write hooks when partial SIPI writes require read-modify-write.

## Dependencies

- Linux helpers: BCD conversion, arithmetic/clamp macros, delays, EWMA state from `main.h`, and mac80211 station/VIF iteration.
- Internal modules: core definitions (`main.h`), register definitions, firmware H2C helpers, debug logging, regulatory domain helpers, and SAR query logic.
- Chip-specific operations provide false-alarm statistics, adaptivity, CFO tracking, DPK tracking, power tracking, CCK PD setting, TX power index programming, RF read/write, and TX path configuration.
- Chip data tables and RFE definitions are consumed through `rtwdev->chip` and `rtw_get_rfe_def()`.

## Integration Points

- The core start/channel paths call `rtw_phy_load_tables()`, `rtw_phy_init()`, and `rtw_phy_set_tx_power_level()`.
- The watchdog calls `rtw_phy_dynamic_mechanism()` under the device mutex after leaving LPS so BB/RF registers are accessible.
- RX processing calls `rtw_phy_parsing_cfo()` with PHY status data to accumulate CFO samples for the associated BSSID.
- Regulatory and SAR code feed `rtw_phy_get_tx_power_index()` through `rtw_regd_get()` and `rtw_query_sar()`.
- Chip table declaration macros in `phy.h` bind static data arrays to the parsers implemented here.

## Risks

- TX power math combines many sources with different units and signs. Mistakes in by-rate normalization, regulatory fallback, SAR limits, or channel group selection can violate power limits or underpower links.
- Table conditional parsing depends on packed bitfields and branch markers; misinterpreting `pos`, `neg`, or branch state can apply the wrong RF/BB settings for a board.
- RF path validation uses `hal->rf_phy_num`; callers using path counts from a different field can trigger invalid path errors or skip valid hardware.
- Dynamic mechanisms run periodically and write live BB/RF state. Running them during scan or power save without the core guards can hurt connectivity or access sleeping hardware.
- Several chip callbacks are optional but some are assumed present (`false_alarm_statistics`, `pwr_track`, `set_tx_power_index`); chip descriptors must match those assumptions.
- Delay pseudo-addresses in configuration tables (`0xfe`, `0xfd`, etc.) are data-driven control flow and easy to break if table formats change.

## Test/Build Signals

- Build signal: exported PHY symbols and rate arrays are consumed by chip/table modules; missing parser prototypes or table macros create broad build failures.
- Initialization signal: PHY table load, supported RFE selection, adaptivity mode logs, and initial DIG reads show the setup path is working.
- Runtime signal: watchdog-driven DIG changes, RSSI updates, RRSR writes, power tracking, CFO accumulation, and TX power table programming exercise the main behavior.
- Failure signal: invalid TX power index address warnings, unsupported RF path errors, invalid channel/regulatory warnings, RFE unsupported errors, and power track table overflow warnings identify the main guardrails.
