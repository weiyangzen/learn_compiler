# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/agn.h

## Purpose

`agn.h` is the central DVM opmode interface header for the Intel `iwlwifi` AGN-era wireless driver. It collects cross-module constants, status bits, helper inlines, and function prototypes that bind together device setup, firmware command submission, RXON configuration, scan, station management, rate handling, calibration, EEPROM parsing, debugfs, power management, Bluetooth coexistence, and TX/RX paths.

This file does not implement most behavior directly. Its main purpose is to define the shared contract used by the DVM `.c` files so they can operate on `struct iwl_priv`, `struct iwl_rxon_context`, firmware command payloads, and mac80211-facing objects consistently.

## Important APIs/Data Structures

- Queue and station constants:
  - `IWLAGN_FIRST_AMPDU_QUEUE` marks queue 11 as the first aggregation queue after queues 0-10.
  - `IWL_AUX_QUEUE` identifies queue 10 for scan dwell TX.
  - `IWL_INVALID_STATION` is the sentinel station ID `255`.
- Driver status bits:
  - `STATUS_RF_KILL_HW`, `STATUS_CT_KILL`, `STATUS_ALIVE`, `STATUS_READY`, `STATUS_SCANNING`, `STATUS_FW_ERROR`, `STATUS_POWER_PMI`, and related values define positions in `priv->status`.
- Firmware and calibration helpers:
  - `iwl_set_calib_hdr()` fills an `iwl_calib_hdr` with a one-group valid calibration operation.
  - `iwl_dvm_send_cmd()` and `iwl_dvm_send_cmd_pdu()` are the shared firmware command submission APIs used by calibration, debugfs, TX/RX setup, power, and other paths.
  - `iwl_send_calib_results()`, `iwl_calib_set()`, and `iwl_calib_free_results()` expose the init calibration result cache implemented in `calib.c`.
- TX status helpers:
  - `iwl_tx_status_to_mac80211()` maps selected firmware TX statuses to mac80211 status flags such as `IEEE80211_TX_STAT_ACK` and `IEEE80211_TX_STAT_TX_FILTERED`.
  - `iwl_is_tx_success()` recognizes `TX_STATUS_SUCCESS` and `TX_STATUS_DIRECT_DONE`.
- Rate helpers:
  - `iwl_ant_idx_to_flags()`, `iwl_hw_get_rate()`, and `iwl_hw_set_rate_n_flags()` encode or decode rate and antenna fields using masks defined in `commands.h`.
- Readiness helpers:
  - `iwl_is_ready()`, `iwl_is_alive()`, `iwl_is_rfkill()`, `iwl_is_ctkill()`, and `iwl_is_ready_rf()` centralize status-bit checks.
  - `iwl_dvm_set_pmi()` updates `STATUS_POWER_PMI` and propagates the state to the transport.
- Station helpers:
  - `IWL_STA_DRIVER_ACTIVE`, `IWL_STA_UCODE_ACTIVE`, `IWL_STA_UCODE_INPROGRESS`, `IWL_STA_LOCAL`, and `IWL_STA_BCAST` describe station entry state.
  - `iwl_sta_id()` retrieves the firmware station ID from `ieee80211_sta->drv_priv`, returning `IWL_INVALID_STATION` on invalid input.

## Control Flow

The header expresses the major runtime flow as prototypes:

1. Device allocation and mac80211 registration are performed through `iwl_alloc_all()`, `iwlagn_mac_setup_register()`, and `iwlagn_mac_unregister()`.
2. Firmware boot and alive handling flow through `iwl_load_ucode_wait_alive()`, `iwl_init_alive_start()`, `iwl_alive_start()`, `iwl_run_init_ucode()`, and calibration replay via `iwl_send_calib_results()`.
3. RXON state is initialized, updated, and committed through `iwl_connection_init_rx_config()`, `iwlagn_set_rxon_chain()`, `iwl_set_rxon_channel()`, `iwl_set_flags_for_band()`, and `iwlagn_commit_rxon()`.
4. Runtime operations dispatch through scan, TX, RX, station, rate, Bluetooth coexistence, and power helpers declared here.
5. Shutdown and restart paths use `iwl_down()`, `iwl_cancel_deferred_work()`, and `iwlagn_prepare_restart()`.

The inline control flow is small but important: TX completion status is masked with `TX_STATUS_MSK` before mac80211 mapping, readiness checks reject `STATUS_EXIT_PENDING`, and PMI updates must keep the local status bit and transport state synchronized.

## Dependencies

`agn.h` includes `iwl-config.h` and `dev.h`, and it relies on command and status definitions that are made available through the broader DVM include graph, including `commands.h` symbols such as `TX_STATUS_*`, `RATE_MCS_*`, and calibration command structures.

It depends on kernel/mac80211 types including `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_sta`, `struct ieee80211_key_conf`, `struct ieee80211_channel`, `struct cfg80211_wowlan`, `struct dentry`, `struct napi_struct`, and `enum nl80211_band`. It also depends on iwlwifi transport and opmode types such as `struct iwl_priv`, `struct iwl_trans`, `struct iwl_host_cmd`, `struct iwl_op_mode`, `struct iwl_rx_cmd_buffer`, `struct iwl_dvm_cfg`, and `struct iwl_nvm_data`.

## Integration Points

- mac80211 integrates through `iwlagn_hw_ops`, registration helpers, TX entry points, BSS config callbacks, aggregation controls, key management, and station lifecycle functions.
- Firmware integration is centered on command IDs and payloads from `commands.h`, with `iwl_dvm_send_cmd*()` as the transport boundary.
- Calibration integration connects `agn.h` to `calib.c` and firmware PHY calibration commands via `iwl_set_calib_hdr()` and the calibration result APIs.
- Debugfs integration is conditional on `CONFIG_IWLWIFI_DEBUGFS` through `iwl_dbgfs_register()`.
- Debug logging integration is conditional on `CONFIG_IWLWIFI_DEBUG`, including TX failure reason string helpers and `IWL_DEBUG_QUIET_RFKILL()`.
- Power management and suspend paths are conditional on `CONFIG_PM_SLEEP`.

## Risks

- Because this file is a wide cross-module contract, changing a prototype, constant, or inline helper can affect many DVM subsystems at once.
- Status bit meanings are encoded as numeric bit positions. Reusing or renumbering them would silently corrupt state checks across the driver.
- The TX status mapping intentionally maps only selected firmware statuses to mac80211 flags; adding firmware statuses without updating these helpers can lose reporting fidelity.
- The rate and antenna helpers assume the `RATE_MCS_*` bit layout from `commands.h`; mismatches would produce invalid firmware rate encodings.
- `iwl_sta_id()` assumes mac80211 station private data contains `struct iwl_station_priv`; misuse with an uninitialized station private area would produce invalid IDs.
- Conditional debugfs, debug, and PM declarations must match the corresponding `.c` build guards to avoid missing-symbol or unused-code issues.

## Test/Build Signals

- Compile coverage should include configurations with and without `CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_IWLWIFI_DEBUG`, and `CONFIG_PM_SLEEP`, because this header changes declarations and inline fallbacks under those options.
- A successful DVM build validates the prototype consistency between this header and implementation files such as `calib.c` and `debugfs.c`.
- Runtime signals include successful firmware alive transitions, RXON commits, scan start/cancel, station add/remove, TX completions mapped correctly into mac80211, and debugfs registration when enabled.
- Calibration-specific build signals include successful use of `iwl_set_calib_hdr()` with structures from `commands.h`, especially `struct iwl_calib_chain_noise_gain_cmd`.
