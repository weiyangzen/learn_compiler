# Research: sources/linux/drivers/net/wireless/realtek/rtw89/phy.c

## Purpose

`phy.c` is the central PHY-layer implementation for the Realtek `rtw89` wireless driver. It translates mac80211 station, channel, regulatory, firmware, and efuse state into baseband/RF register programming, firmware H2C commands, and driver-maintained PHY dynamic-management state. The file covers rate adaptation setup and reports, BB/RF table initialization, transmit-power by-rate and regulatory limits, RF calibration command waits and C2H reports, TSSI/CFO tracking, PHY statistics, environmental monitoring, DIG/EDCCA tuning, antenna diversity, RFK table parsing, and AX-generation PHY operation registration.

The source is mostly glue between generic kernel/mac80211 concepts and chip-specific descriptors exposed through `rtwdev->chip`, `rtwdev->chip->ops`, and `rtwdev->chip->phy_def`. Many exported functions are called by other rtw89 modules, while large static sections implement AX-generation defaults and common helpers shared by chip variants.

## Important APIs and Data Structures

Important exported APIs include:

- Rate/channel helpers: `rtw89_phy_ra_update_sta_link()`, `rtw89_phy_ra_update_sta()`, `rtw89_phy_ra_update()`, `rtw89_phy_ra_assoc()`, `rtw89_phy_rate_pattern_vif()`, `rtw89_phy_ra_recalc_agg_limit()`, `rtw89_phy_get_txsc()`, and `rtw89_phy_get_txsb()`.
- RF accessors: `rtw89_phy_read_rf()`, `rtw89_phy_read_rf_v1()`, `rtw89_phy_read_rf_v2()`, `rtw89_phy_read_rf_v3()`, `rtw89_phy_write_rf()`, `rtw89_phy_write_rf_v1()`, `rtw89_phy_write_rf_v2()`, and `rtw89_phy_write_rf_v3()`.
- Initialization and indexed register access: `rtw89_phy_init_bb_reg()`, `rtw89_phy_init_bb_afe()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_write32_idx()`, `rtw89_phy_write32_idx_set()`, `rtw89_phy_write32_idx_clr()`, `rtw89_phy_read32_idx()`, `rtw89_phy_set_phy_regs()`, and `rtw89_phy_write_reg3_tbl()`.
- Transmit-power and antenna gain: `rtw89_phy_ant_gain_init()`, `rtw89_phy_ant_gain_pwr_offset()`, `rtw89_print_ant_gain()`, `rtw89_phy_load_txpwr_byrate()`, `rtw89_phy_raw_byr_seek()`, `rtw89_phy_read_txpwr_byrate()`, `rtw89_phy_read_txpwr_limit()`, and `rtw89_phy_read_txpwr_limit_ru()`.
- Firmware event and RF calibration APIs: `rtw89_phy_c2h_chk_atomic()`, `rtw89_phy_c2h_handle()`, `rtw89_phy_rfk_pre_ntfy_and_wait()`, `rtw89_phy_rfk_tssi_and_wait()`, `rtw89_phy_rfk_iqk_and_wait()`, `rtw89_phy_rfk_dpk_and_wait()`, `rtw89_phy_rfk_txgapk_and_wait()`, `rtw89_phy_rfk_dack_and_wait()`, `rtw89_phy_rfk_rxdck_and_wait()`, `rtw89_phy_rfk_txiqk_and_wait()`, and `rtw89_phy_rfk_cim3k_and_wait()`.
- Dynamic management and parsing: `rtw89_phy_cfo_track_work()`, `rtw89_phy_cfo_track()`, `rtw89_phy_cfo_parse()`, `rtw89_phy_ul_tb_assoc()`, `rtw89_phy_ul_tb_ctrl_track()`, `rtw89_phy_antdiv_parse()`, `rtw89_phy_stat_track()`, `rtw89_phy_nhm_setting_init()`, `rtw89_phy_nhm_get_result()`, `rtw89_phy_nhm_trigger()`, `rtw89_phy_env_monitor_track()`, `rtw89_phy_dig_reset()`, `rtw89_phy_dig_suspend()`, `rtw89_phy_dig_resume()`, `rtw89_phy_dig()`, `rtw89_phy_tx_path_div_track()`, `rtw89_phy_antdiv_work()`, `rtw89_phy_antdiv_track()`, `rtw89_phy_dm_init()`, `rtw89_phy_dm_reinit()`, `rtw89_phy_dm_init_data()`, `rtw89_phy_set_bss_color()`, `rtw89_rfk_chan_lookup()`, `rtw89_rfk_parser()`, `rtw89_phy_tssi_ctrl_set_bandedge_cfg()`, `rtw89_encode_chan_idx()`, `rtw89_decode_chan_idx()`, `rtw89_phy_config_edcca()`, `rtw89_phy_edcca_thre_calc()`, `rtw89_phy_edcca_track()`, `rtw89_phy_get_kpath()`, and `rtw89_phy_get_syn_sel()`.

Important data structures manipulated in this file include:

- `struct rtw89_dev`, the root driver device state. This file reads and mutates `hal`, `fw`, `efuse`, `phystat`, `cfo_tracking`, `tssi`, `ul_tb_info`, `antdiv`, `tas`, `stats`, regulatory/SAR state, RFK wait state, BB contexts, and chip descriptors.
- `struct rtw89_chip_info`, `struct rtw89_phy_gen_def`, `struct rtw89_ccx_regs`, `struct rtw89_physts_regs`, `struct rtw89_cfo_regs`, and register descriptor tables, which define chip-generation behavior and register layouts.
- `struct rtw89_sta_link`, `struct rtw89_vif_link`, `struct ieee80211_link_sta`, and `struct ieee80211_vif`, which feed rate adaptation, RSSI, NSS, bandwidth, GI/LTF, MLO/link, and aggregate-limit decisions.
- `struct rtw89_ra_info` and `struct rtw89_ra_report`, which are populated for firmware rate-control H2C and updated from firmware RA C2H reports.
- `struct rtw89_txpwr_byrate`, `struct rtw89_txpwr_limit_ax`, `struct rtw89_txpwr_limit_ru_ax`, `struct rtw89_rate_desc`, and regulatory rule tables, which model by-rate and per-channel power constraints.
- `struct rtw89_fw_h2c_rf_reg_info`, `struct rtw89_rfk_wait_info`, `struct rtw89_h2c_rf_tssi`, and RFK C2H report structs used for firmware-mediated RF programming/calibration.
- `struct rtw89_env_monitor_info`, `struct rtw89_dig_info`, `struct rtw89_antdiv_info`, `struct rtw89_antdiv_stats`, and `struct rtw89_edcca_bak`, which hold dynamic PHY-management state.

Static constants and masks are pervasive. Notable examples are rate-mask arrays for HT/VHT/HE/EHT NSS, RSSI-to-RA-floor thresholds, TX power rate-series dimensions, TSSI group mappings, CCX register descriptors, PHY status descriptors, and the exported `rtw89_phy_gen_ax` AX-generation definition.

## Control Flow

Rate adaptation starts from station capability and channel state. `rtw89_phy_ra_sta_update()` builds a rate mask from EHT/HE/VHT/HT/legacy capabilities, constrains it by driver TX NSS, RSSI floor, user bitrate masks, P2P rate-pattern overrides, bandwidth, STBC/LDPC, GI/LTF, DCM, and CSI capability. `rtw89_phy_ra_update_sta_link()` and `rtw89_phy_ra_assoc()` wrap the calculation under RCU station-link dereference, set update flags or initial rate levels, then send `rtw89_fw_h2c_ra()`. Firmware RA reports flow back through `rtw89_phy_c2h_handle()`, dispatch into the RA C2H table, update `rtw89_ra_report`, derive cfg80211 `rate_info`, and adjust per-station AMSDU aggregation when the calculated max length changes.

BB/RF initialization is table driven. `rtw89_phy_init_bb_reg()` selects firmware element tables when present, otherwise chip tables, then calls `rtw89_phy_init_reg()`. That helper selects the correct conditional table headline for RFE/CV, walks branch/check/end pseudo-records, and calls the selected config callback for matched entries. RF initialization follows the same table walker through `rtw89_phy_init_rf_reg()`, optionally storing RF register writes into firmware H2C pages and sending them by `rtw89_phy_config_rf_reg_fw()`. Magic register addresses `0xf9` through `0xfe` encode delays in table streams. DBCC-aware register access uses `rtw89_phy0_phy1_offset()` to map PHY0 addresses onto PHY1 where needed.

RF register access has direct and indirect paths. The base `rtw89_phy_read_rf()` and `rtw89_phy_write_rf()` use chip RF base addresses. Versioned variants choose direct access when the address has ADSEL set, otherwise use SWSI/HWSI-style polling sequences with generation-specific registers and busy/done masks. Masked writes in v2/v3 indirect paths perform read-modify-write against the full RF value.

Transmit power flows from static per-rate tables, regulatory/RFE rules, SAR, TPE constraints, and optional antenna-gain offsets into MAC TX power pages. `rtw89_phy_load_txpwr_byrate()` loads packed table bytes into `rtwdev->byr`. `rtw89_phy_read_txpwr_limit()` and `rtw89_phy_read_txpwr_limit_ru()` choose band-specific rule arrays, fall back to world-wide limits when a regulatory entry is zero, apply digital-antenna gain handling, convert RF units to MAC units, and cap by SAR and 6 GHz TPE. The AX `set_txpwr_*` functions fill by-rate, offset, normal-limit, and RU-limit pages and write them through MAC TX power registers.

Firmware C2H processing is a class/function dispatcher. `rtw89_phy_c2h_handle()` selects RA, RFK log, RFK report, or DM handler arrays. RFK command APIs prepare a completion, send a firmware H2C calibration command, then wait for state completion, with a fixed-delay SER fallback. RFK logs validate content lengths and emit debug state for IQK, DPK, DACK, RXDCK, TSSI, TXGAPK, TAS power, TXIQK, and CIM3K. RFK report state completion updates `rtwdev->rfk_wait` and wakes waiters.

Dynamic PHY management is split into periodic trackers. CFO tracking parses per-macid CFO samples, averages them differently for one-station and multi-station modes, adjusts crystal capacitor values within bounds, programs DCFO compensation, and resets counters. Statistics tracking samples RF thermal values, handles thermal protection by firmware TX duty H2C, and updates per-BB minimum RSSI. Environmental monitoring configures and triggers CCX/IFS-CLM/NHM measurements, reads reports, derives percentages/per-mille/utilities, and manages racing levels. DIG reads gain tables, computes RSSI/false-alarm driven gain-code and IGI settings, supports suspend/resume, and handles MCC-specific adjustments. EDCCA tracking computes thresholds from minimum RSSI and logs hardware EDCCA reports when debug is enabled. Antenna diversity accumulates per-antenna RSSI/EVM statistics, trains/switches antennas, and schedules work through `wiphy_work`.

At the bottom, `rtw89_phy_gen_ax` binds AX-generation register descriptors and function pointers for baseband gain configuration, RF NCTL preinit, PHY1 offset calculation, and TX power programming. Other chip generation definitions can reuse common helpers while supplying different descriptors elsewhere.

## Dependencies

The file includes only rtw89 local headers: `acpi.h`, `chan.h`, `coex.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `ps.h`, `reg.h`, `sar.h`, `txrx.h`, and `util.h`. Through those headers it depends on Linux kernel and mac80211 facilities such as RCU station access, cfg80211 bitrate masks/rate-info calculation, `ieee80211_iterate_stations_atomic()`, `wiphy_delayed_work_queue()`, completions, EWMA helpers, bitfield macros, `read_poll_timeout*()`, endian helpers, `sk_buff`, regulatory band/channel definitions, and SAR/query helpers.

Key internal dependencies are:

- Firmware H2C/C2H helpers from the rtw89 firmware layer, including RA setup, RF register page H2C, RFK commands, TX duty control, and dummy C2H handlers.
- MAC register and TX power write helpers, including indexed MAC writes and XTAL SI access.
- Channel helpers such as `rtw89_chan_get()`, `rtw89_mgnt_chan_get()`, `rtw89_get_6ghz_span()`, `rtw89_iterate_entity_chan()`, and band conversion helpers.
- Chip descriptors containing RF base addresses, register tables, NCTL tables, gain tables, EDCCA/CCX/NHM descriptors, RF path counts, chip generation/id, feature booleans, and operation callbacks.
- Regulatory, SAR, ACPI, and RFE parameter sources for transmit power and antenna-gain decisions.
- Bluetooth coexistence notification through `rtw89_btc_ntfy_wl_sta()` when RSSI changes enough.

Hardware dependencies are extensive. Many functions write raw PHY/MAC/RF registers, poll busy/done bits, and encode hardware table formats. The implementation assumes the relevant chip descriptors match the hardware generation and firmware feature bits.

## Integration Points

`phy.c` integrates with mac80211 station lifecycle through rate update/association functions and station iteration callbacks. It turns mac80211 link capabilities and user bitrate masks into firmware RA commands and maps firmware RA reports back into mac80211 aggregate recalculation and `rate_info` fields.

It integrates with firmware through H2C commands and C2H dispatch. RF calibration, RF register programming, rate adaptation, TAS power accounting, low-power reports, scan reports, and thermal protection all cross this boundary.

It integrates with chip-specific modules through `rtwdev->chip`, `rtwdev->chip->ops`, `rtwdev->chip->mac_def`, `rtwdev->chip->phy_def`, and many chip table pointers. The exported `rtw89_phy_gen_ax` is a concrete registration block used by AX chips to inherit this file's default implementations.

It integrates with power/regulatory subsystems by combining RFE rule tables, 2/5/6 GHz regulatory domains, SAR results, 6 GHz TPE constraints, ACPI antenna-gain RTAG data, and firmware feature flags. The resulting limits are programmed into hardware TX power pages and queried by other driver paths.

It integrates with runtime work scheduling through `wiphy_work` and delayed work for CFO and antenna diversity, and with PHY statistics/DIG/EDCCA/environment monitor watchdog-style calls from the driver's DM loop.

## Risks

Register programming is high risk because many helpers write raw addresses and masks derived from chip tables. A wrong chip descriptor, PHY0/PHY1 offset, DBCC mode, or generation-specific accessor can silently program the wrong hardware block.

Rate-mask construction is sensitive to capability interpretation. EHT/HE/VHT/HT MCS maps, NSS limits, RSSI masks, configured bitrate masks, and rate-pattern forcing all intersect; an overly restrictive mask can leave no usable high rates, while an overly broad mask can ask firmware to use unsupported rates.

Firmware ABI compatibility is a major risk. C2H parsers assume specific struct layouts and length checks; RA report format changes depend on `chip_gen`, and RFK/TSSI logs rely on exact report sizes. Feature bits such as old HT RA format, RFK pre-notify, NO_POWER_DIFFERENCE, and chip generation gates must match firmware behavior.

Transmit power handling is compliance-sensitive. The code combines regulatory tables, ACPI antenna gain, SAR, TPE, band/channel indexing, and unit conversions. Off-by-one channel-index errors, wrong 6 GHz subband mapping, or incorrect min/fallback logic can produce invalid power limits.

Concurrency and context constraints matter. Several C2H handlers are declared atomic-capable, station iteration uses RCU, RF access polling uses atomic variants in places, and workqueue callbacks require wiphy locking. Calling paths must preserve these assumptions.

Some algorithms have edge-case sensitivity. CFO multi-station TP-weighted mode currently uses a throughput-weighted accumulator that is not visibly populated in the same calculation block, DIG and EDCCA depend on fresh RSSI/statistics, and antenna-diversity EVM averaging divides by non-legacy plus OFDM packet counts after stats collection. The surrounding call cadence must avoid empty or stale data paths.

## Test and Build Signals

Build signals are mostly compile-time and integration oriented:

- Numerous `EXPORT_SYMBOL()` entries show this file is linked against other rtw89 objects; missing prototypes or signature drift should fail module builds.
- `BUILD_BUG_ON()` and `static_assert()` checks validate TX power page struct sizes, rate packing assumptions, RU offset table size, and RFK handler table size.
- The AX generation descriptor `rtw89_phy_gen_ax` must satisfy `struct rtw89_phy_gen_def`; descriptor shape changes should fail at compile time.
- Kernel helpers such as `read_poll_timeout_atomic()`, bitfield macros, endian conversion, and mac80211 structs provide type-checking for many hardware access paths.

Runtime validation signals are largely debug/warn paths:

- RF accessors warn or error on unsupported RF paths and busy timeouts.
- PHY table initialization reports invalid packages, failed conditional branch loading, oversized RF H2C pages, and unknown gain/table config types.
- C2H parsers reject invalid LPS/RFK report lengths and log unsupported class/function combinations once.
- RFK wait APIs report timeout or non-OK firmware completion state.
- TX power code warns on invalid band/bandwidth or unknown channels.
- DIG, CFO, EDCCA, environment monitor, RFK, TSSI, SAR, TXPWR, and PHY tracking paths emit detailed `rtw89_debug()` telemetry under the corresponding debug masks.

Practical tests should include rtw89 module build coverage for affected chip configs, association on 2.4/5/6 GHz channels, HE/EHT-capable rate negotiation, configured bitrate-mask forcing, DBCC/MLO mode smoke tests, RFK command completion, scan EDCCA save/restore, SAR/regulatory power-limit validation, suspend/resume around DIG/CFO work, and debug capture of C2H RA/RFK reports. Hardware-in-loop testing is essential because most behavior depends on firmware, EFUSE/ACPI data, and real register side effects.
