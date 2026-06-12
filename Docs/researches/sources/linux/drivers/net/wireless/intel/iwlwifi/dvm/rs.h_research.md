# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/rs.h

## Purpose

This header defines the public and shared internal types used by the DVM iwlwifi rate scaling implementation. It provides rate indices, masks, PLCP/IEEE rate encodings, rate-search constants, modulation table identifiers, and per-station rate-control state consumed primarily by `rs.c` and station setup code.

## Important APIs and Data Structures

- `struct iwl_rate_info`: describes one driver rate index, including firmware PLCP encodings for legacy/SISO/MIMO2/MIMO3, IEEE rate value, and previous/next rate-walk indices.
- `IWL_RATE_*_INDEX`, `IWL_RATE_*_MASK`, `IWL_RATE_*_PLCP`, and `IWL_RATE_*_IEEE`: the canonical mapping between DVM rate-control indices, firmware command fields, and mac80211-visible rates.
- `enum iwl_table_type`: identifies link-quality table modes: `LQ_G`, `LQ_A`, `LQ_SISO`, `LQ_MIMO2`, and `LQ_MIMO3`.
- `is_legacy()`, `is_siso()`, `is_mimo2()`, `is_mimo3()`, `is_mimo()`, and `is_Ht()`: classification macros used throughout rate scaling.
- `struct iwl_rate_scale_data`: sliding-window history for one rate, including bitmap history, counters, success ratio, average throughput, and timestamp.
- `struct iwl_scale_tbl_info`: one active or search modulation table with table type, antenna mask, SGI/HT40/dup flags, expected throughput table, current firmware rate, and per-rate windows.
- `struct iwl_traffic_load`: per-TID recent traffic accounting used to decide when to start aggregation.
- `struct iwl_lq_sta`: per-station rate-control state passed between mac80211 and the driver.
- `first_antenna()`: inline helper selecting the first present antenna bit in A/B/C order.
- Public functions: `iwl_rs_rate_init()`, `iwlagn_rate_control_register()`, and `iwlagn_rate_control_unregister()`.

## Control Flow

`rs.h` itself contains no complex runtime control flow, but its definitions shape `rs.c`'s state machine. Rate-control initialization fills `struct iwl_lq_sta`, sets one of two `lq_info[]` tables active, and writes `struct iwl_link_quality_cmd lq`. TX status then updates `struct iwl_rate_scale_data win[]` entries, and table searches swap or invalidate `lq_info[active_tbl]` and `lq_info[1 - active_tbl]`.

The constants divide rate selection into legacy and HT policy. Legacy and non-legacy modes have different success/failure/table-count thresholds, and table-specific switch action constants define what each table's next search action means. Aggregation constants define the per-TID time buckets used by `rs.c` to detect load.

## Dependencies

The header includes `<net/mac80211.h>` for station, band, and HT-capability types, `iwl-config.h` for hardware configuration constants, and `commands.h` for firmware command structures such as `struct iwl_link_quality_cmd`. It assumes antenna bit definitions, TID counts, and rate flag masks are available to translation units including the DVM driver headers.

## Integration Points

- `rs.c` owns almost all state transitions for the structures defined here.
- `sta.c` uses `iwl_rs_rate_init()` and stores `struct iwl_lq_sta` inside station private data.
- Firmware link-quality commands use the `lq` field inside `struct iwl_lq_sta`.
- mac80211 rate-control registration is exposed through the register/unregister declarations.
- Debugfs support in `rs.c` reads many fields from `iwl_lq_sta` and `iwl_scale_tbl_info`.

## Risks

- The rate index order is non-linear with CCK rates placed before OFDM, while table-specific index tables begin with OFDM. Callers must consistently convert between these spaces.
- Several constants encode firmware assumptions, including legacy 60M placeholders and MIMO PLCP ranges. Incorrect updates can silently break rate selection.
- The `TIME_WRAP_AROUND()` macro handles unsigned millisecond wrapping manually; misuse outside the expected traffic-load window could produce surprising values.
- `first_antenna()` defaults to `ANT_C` if neither A nor B is set, so callers must ensure masks are valid before relying on it.
- `struct iwl_lq_sta` mixes algorithm state, firmware command state, debugfs state, aggregation state, and driver back-pointers, making partial initialization risky.

## Test and Build Signals

Build signals include successful compilation of `rs.c`, `sta.c`, and any file using `iwl_rates` with no enum/mask mismatches. Runtime validation should show correct rate-control registration, successful station rate initialization, valid firmware LQ commands for legacy and HT stations, and sane debugfs output. Edge coverage should include 2.4 GHz CCK/OFDM, 5 GHz OFDM-only, SISO, MIMO2, MIMO3, HT40, SGI, aggregation, and single-chain devices.
