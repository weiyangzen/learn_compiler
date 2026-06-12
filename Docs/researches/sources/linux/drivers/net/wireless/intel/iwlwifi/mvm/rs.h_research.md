# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/rs.h

## Purpose

`rs.h` is the shared rate-scaling interface and data-model header for the iwlwifi MVM driver. It defines the common rate indices, masks, table types, per-station rate-scaling state structures, firmware-offload state structure, helper macros for classifying rates, packed TX-status metadata, and public function prototypes used by `rs.c`, `rs-fw.c`, RX handling, station management, and driver registration.

The header is the contract between the host-driver rate-control implementation and the firmware-offloaded TLC implementation.

## Important APIs/Data Structures

- `struct iwl_rs_rate_info` maps logical driver rate indices to firmware PLCP codes for legacy, HT SISO/MIMO2, and VHT SISO/MIMO2 encodings, plus previous/next legacy navigation.
- Rate index and mask definitions cover legacy OFDM/CCK plus MCS indexes. `IWL_RATES_MASK`, `IWL_RATE_*_MASK`, and `LINK_QUAL_MAX_RETRY_NUM` are used when building retry tables and active rate sets.
- `enum iwl_table_type` describes internal rate families: legacy A/G, HT SISO/MIMO2, VHT SISO/MIMO2, HE SISO/MIMO2, and sentinels.
- `struct rs_rate` is the normalized internal rate descriptor shared by many helpers: index, table type, antenna, bandwidth, SGI, LDPC, STBC, and BFER.
- The `is_type_*()` and `is_*()` macros are the main type predicates used by rate conversion, throughput-table selection, and fallback construction.
- `struct iwl_lq_sta_rs_fw` stores firmware-offloaded RS data: last rate reported by firmware and persistent station/link RSSI/debug fields.
- `struct iwl_rate_scale_data` stores a sliding history window for one rate or TX-power reduction: bitmap, success counter, total counter, success ratio, and average throughput.
- `enum rs_column` and `enum rs_ss_force_opt` name driver RS search columns and debug-forced single-stream options.
- `struct iwl_scale_tbl_info` stores one active/search table: current rate, column, expected throughput table pointer, per-rate windows, and per-TPC windows.
- `struct iwl_lq_sta` is the full driver-managed per-station RS state.
- `RS_DRV_DATA_*` macros pack/unpack reduced TX power and LQ color into `ieee80211_tx_info.status.status_driver_data[0]`.

## Control Flow

This header does not contain executable control flow, but it defines the state that drives both rate-control paths. Driver RS allocates and initializes `struct iwl_lq_sta`, fills its `struct iwl_lq_cmd`, updates `struct iwl_scale_tbl_info` windows from TX status, and uses `enum rs_column` and `enum iwl_table_type` to search between rate families. Firmware RS initializes `struct iwl_lq_sta_rs_fw` and later updates it from TLC notifications.

The public dispatcher `iwl_mvm_rs_rate_init()` selects either firmware RS or driver RS at runtime. `iwl_mvm_rs_tx_status()` feeds TX status into the driver RS path. `iwl_mvm_tx_protection()` similarly dispatches RTS/CTS protection changes to firmware or driver implementation.

## Dependencies

The header includes mac80211, `iwl-config.h`, `fw-api.h`, and `iwl-trans.h`. It forward-declares MVM station/link structures where possible and otherwise relies on firmware rate constants, antenna masks, LQ command definitions, and mac80211 station/vif/link types.

Its compile-time shape depends on `CONFIG_MAC80211_DEBUGFS` and `CONFIG_IWLWIFI_DEBUGFS`, which add fixed-rate, forced-TPC, single-stream debug controls, and debug frame-stat reset declarations.

## Integration Points

- `rs.c` is the primary consumer of `struct iwl_lq_sta`, `struct rs_rate`, table/column enums, masks, and prototypes.
- `rs-fw.c` consumes `struct iwl_lq_sta_rs_fw`, public firmware RS prototypes, and common rate indices.
- RX handling calls `rs_update_last_rssi()` declared here, and debug RX statistics can call `iwl_mvm_reset_frame_stats()` when enabled.
- TX paths use `RS_DRV_DATA_PACK()` and `RS_DRV_DATA_LQ_COLOR_GET()` to correlate TX completions with the LQ table version and reduced-TX-power level.
- Station add/link flows call `iwl_mvm_rs_add_sta()` and `iwl_mvm_rs_add_sta_link()` to set up firmware-RS persistent state.

## Risks

- Many macros encode assumptions about maximum NSS, antenna masks, rate-index ordering, and firmware bit layouts. A mismatch with `fw-api.h` or mac80211 rate definitions can silently corrupt rate tables.
- `struct iwl_lq_sta` deliberately preserves the `pers` sub-structure across reinitialization by clearing only up to `offsetof(..., pers)`. Reordering fields around `pers` would affect persistent-state semantics.
- `status_driver_data[0]` packing uses pointer-sized casts. Both producer and consumer must keep the exact bit allocation for reduced TPC and LQ color.
- The driver RS structures are deflink-centric, while firmware RS has explicit link support. Future MLO work must avoid assuming these state layouts are interchangeable.
- Debugfs-only fields affect structure layout and code paths, so both debug and non-debug builds matter.

## Test/Build Signals

Header changes should be validated by compiling all consumers: `rs.c`, `rs-fw.c`, RX code, and any MVM station/TX files using these prototypes or packing macros. Useful signals are missing prototype errors, structure member mismatches under debugfs config changes, and warnings from rate-type macro misuse.

Runtime checks should focus on TX status color/TPC extraction, preservation of persistent RSSI/debug fields across rate reinit, and correct function dispatch between TLC offload and driver RS modes.
