# Research: sources/linux/drivers/net/wireless/ath/ath9k/antenna.c

## Purpose

This file implements ath9k antenna diversity combining logic. It samples receive RSSI and antenna configuration from RX status, tracks main versus alternate antenna performance, performs short and quick scans across LNA combinations, selects main/alternate LNA configurations, computes fast-diversity bias, and writes the selected configuration back to hardware.

## Important APIs/Data Structures

- `ath_ant_comb_scan()` is the exported entry point. It is called with `struct ath_softc` and `struct ath_rx_status` to update antenna-combining state from received packets.
- `struct ath_ant_comb` stores sampled packet counts, RSSI totals, scan state, quick-scan state, thresholds, selected configurations, ratios, and cached per-LNA RSSI values.
- `struct ath_hw_antcomb_conf` stores the hardware antenna diversity configuration, including main/alt LNA configuration, diversity group, gain table bits, fast diversity bias, and LNA switching deltas.
- Helper functions include `ath_is_alt_ant_ratio_better()`, `ath_ant_div_comb_alt_check()`, `ath_lnaconf_alt_good_scan()`, `ath_ant_set_alt_ratio()`, `ath_select_ant_div_from_quick_scan()`, `ath_ant_div_conf_fast_divbias()`, `ath_ant_try_scan()`, `ath_ant_try_switch()`, and `ath_ant_short_scan_check()`.

## Control Flow

`ath_ant_comb_scan()` extracts current and main antenna configuration from `rs->rs_rssi_ctl[2]` and reads main/alternate RSSI from `rs->rs_rssi_ctl[0]` and `[1]`. It adjusts ratio thresholds based on alternate RSSI, accumulates packet counts and RSSI totals only when both RSSI values are positive, and updates debug statistics for main or alternate receive paths.

The function returns early until enough packets have been sampled, unless aggregation state or short-scan logic allows a decision. Once a decision window closes, it computes alternate receive ratio plus average main and alternate RSSI, reads current hardware configuration with `ath9k_hw_antdiv_comb_conf_get()`, and advances the scan state machine. Periodic count windows can mark the alternate path as good, start scans, and initialize quick-scan choices.

When not scanning, `ath_ant_try_switch()` can immediately swap between LNA1 and LNA2 if the alternate antenna is sufficiently better. Otherwise, scan flows try A+B and A-B combinations via `ath_ant_try_scan()` or choose from quick-scan results via `ath_select_ant_div_from_quick_scan()`. The selected configuration then passes through `ath_ant_div_conf_fast_divbias()`, is written to hardware with `ath9k_hw_antdiv_comb_conf_set()`, debug state is recorded, and sample counters are reset.

## Dependencies

The file includes `ath9k.h` and relies on ath9k hardware configuration accessors, RX status layout, jiffies/time helpers, antenna constants/macros, and debug statistic helpers. It uses hardware-defined LNA configuration constants such as `ATH_ANT_DIV_COMB_LNA1`, `ATH_ANT_DIV_COMB_LNA2`, `ATH_ANT_DIV_COMB_LNA1_PLUS_LNA2`, and `ATH_ANT_DIV_COMB_LNA1_MINUS_LNA2`.

## Integration Points

`antenna.c` is built into the main `ath9k.o` object. Receive processing calls `ath_ant_comb_scan()` when antenna diversity combining is enabled and RX status data is available. The file integrates with hardware through `ath9k_hw_antdiv_comb_conf_get()` and `ath9k_hw_antdiv_comb_conf_set()`, and with driver diagnostics through `ANT_STAT_INC()`, `ANT_LNA_INC()`, and `ath9k_debug_stat_ant()`.

## Risks

- The algorithm depends on enough representative packets. Low traffic, aggregation, or biased traffic can lead to poor antenna choices.
- RSSI values are accepted only when positive; invalid or hardware-specific RSSI semantics can suppress learning.
- Several thresholds and magic fast-diversity bias values are hardware tuned. Changing them can significantly affect link quality.
- The state machine spans normal scan, short scan, quick scan, and immediate switching paths, so small edits can create stuck scan states or oscillation.
- Hardware group-specific behavior differs across `div_group` values; applying a rule to the wrong group can select bad LNA combinations.

## Test/Build Signals

Build signals include successful compilation into `ath9k.o` and resolution of antenna constants and hardware accessor functions. Runtime signals include changing antenna debug counters, stable updates from `ath9k_hw_antdiv_comb_conf_get/set()`, scan state transitions under controlled RSSI changes, no excessive switching under steady RSSI, and improved or stable packet reception when alternate antenna paths are stronger.
