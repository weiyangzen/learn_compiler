# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/debugfs.c

## Purpose

`debugfs.c` implements the DVM debugfs interface for Intel `iwlwifi` AGN devices. It exposes driver state, firmware memory, firmware statistics, calibration state, radio controls, and diagnostic triggers through debugfs files grouped under `data`, `debug`, and `rf` directories.

The file is diagnostic and control-oriented. Most handlers are simple read/write file operations that copy user input, validate driver readiness, inspect or mutate `struct iwl_priv`, and sometimes send firmware commands.

## Important APIs/Data Structures

- Debugfs helper macros:
  - `DEBUGFS_ADD_FILE()` creates a debugfs file using the `iwl_dbgfs_<name>_ops` operations table.
  - `DEBUGFS_READ_FILE_OPS()`, `DEBUGFS_WRITE_FILE_OPS()`, and `DEBUGFS_READ_WRITE_FILE_OPS()` generate `struct file_operations` with `simple_open` and `generic_file_llseek`.
- Registration API:
  - `iwl_dbgfs_register(struct iwl_priv *priv, struct dentry *dbgfs_dir)` creates `data`, `debug`, and `rf` directories, registers all files, conditionally adds debug/log and BT files, and creates a mac80211 debugfs symlink when possible.
- Data files:
  - `sram`, `wowlan_sram`, `nvm`, `stations`, `channels`, `status`, `rx_handlers`, `qos`, `sleep_level_override`, `current_sleep_command`, `thermal_throttling`, `disable_ht40`, and `temperature`.
- Debug files:
  - `power_save_status`, `clear_ucode_statistics`, `missed_beacon`, `plcp_delta`, `rf_reset`, `ucode_rx_stats`, `ucode_tx_stats`, `ucode_general_stats`, `txfifo_flush`, `protection_mode`, `sensitivity`, `chain_noise`, `ucode_tracing`, `ucode_bt_stats`, `reply_tx_error`, `rxon_flags`, `rxon_filter_flags`, `echo_test`, `fw_restart`, and optionally `log_event`.
- RF files:
  - `calib_disabled` exposes calibration disable flags for sensitivity, chain noise, and TX power calibration.
- Formatting helpers:
  - `fmt_value`, `fmt_hex`, `fmt_table`, and `fmt_header` standardize statistics output.
  - `iwl_statistics_flag()` prints metadata from `priv->statistics.flag` and requires `priv->statistics.lock`.

## Control Flow

The common read-handler pattern is:

1. Get `struct iwl_priv *priv` from `file->private_data`.
2. Check readiness if the data requires a live or RF-ready device.
3. Allocate or use a stack buffer.
4. Format current driver or firmware-derived state with `scnprintf()`.
5. Return data through `simple_read_from_buffer()`.
6. Free allocated buffers.

The common write-handler pattern is:

1. Copy a small user buffer with `copy_from_user()`.
2. Parse decimal or hexadecimal input with `sscanf()`.
3. Validate range and readiness.
4. Update `priv` fields, request firmware statistics, send a command, trigger a reset, or toggle tracing.
5. Return the original byte count or a negative errno.

Specific flows:

- `sram` read/write stores an SRAM offset/length and reads firmware SRAM through `iwl_trans_read_mem32()` when RF-ready.
- Statistics readers lock `priv->statistics.lock`, print current/accumulated/delta/max RX, TX, general, and BT stats, then unlock.
- `clear_ucode_statistics` and BT stats request fresh statistics through `iwl_send_statistics_request()`.
- `sleep_level_override` updates debug sleep override under `priv->mutex` and calls `iwl_power_update_mode()`.
- `rf_reset` invokes `iwl_force_rf_reset()`.
- `txfifo_flush` checks RF kill and calls `iwlagn_dev_txfifo_flush()`.
- `echo_test` sends `REPLY_ECHO`.
- `fw_restart` temporarily forces `iwlwifi_mod_params.fw_restart` and sends `REPLY_ERROR` to trigger firmware error handling.
- `ucode_tracing` starts or stops a timer based on requested tracing state.

## Dependencies

The file includes Linux debugfs, kernel, slab, module, IEEE 802.11, and mac80211 headers. It includes DVM/iwlwifi headers `iwl-debug.h`, `iwl-trans.h`, `iwl-io.h`, `dev.h`, and `agn.h`.

Important dependencies include:

- `struct iwl_priv` fields for debugfs state, firmware images, EEPROM/NVM, station tables, TID data, contexts, power data, thermal throttling, statistics, calibration data, BT coexistence, RF reset counters, event log, and module parameters.
- Firmware/transport helpers: `iwl_trans_read_mem32()`, `iwl_read32()`, `iwl_dvm_send_cmd()`, `iwl_dvm_send_cmd_pdu()`, `iwl_send_statistics_request()`, `iwl_dump_nic_event_log()`.
- Driver helpers declared through `agn.h`: readiness checks, channel mode lookup, RF reset, TX FIFO flush, power update, advanced BT coexistence, and TX failure reason helpers.
- Command/statistics definitions from `commands.h` through included headers: RXON flags, statistics structures, command IDs, TX status masks, calibration disable flags, and BT traffic-load enum values.
- Kernel synchronization and user-copy primitives: mutexes, spin locks, timers, `copy_from_user()`, and debugfs creation APIs.

## Integration Points

- Kernel debugfs integration: creates files under the device debugfs tree and exposes them through generated `file_operations`.
- mac80211 integration: optionally creates a symlink named `iwlwifi` in the mac80211 debugfs directory back to the iwlwifi debugfs directory.
- Firmware diagnostics: SRAM reads, event logs, statistics requests, echo tests, forced firmware restart, and uCode tracing all interact with firmware state.
- Calibration diagnostics: `sensitivity`, `chain_noise`, and `calib_disabled` expose and control state maintained by `calib.c`.
- Power/thermal integration: sleep override, current sleep command, power save status, and thermal throttling files expose power-management internals.
- RF and recovery integration: RF reset and TX FIFO flush provide manual diagnostic triggers.
- Bluetooth coexistence integration: BT stats and traffic files expose coexistence state when available.

## Risks

- Many handlers allocate buffers sized by heuristic multipliers. If statistics structures grow or formatting expands, output can truncate silently through `scnprintf()`.
- Some writes mutate live driver state from debugfs. Incorrect inputs can alter calibration disable bits, thresholds, power behavior, or force resets.
- Readiness checks vary by handler (`iwl_is_alive()`, `iwl_is_ready()`, `iwl_is_ready_rf()`, RF kill checks, or no check). A missing check can expose stale data or issue commands at the wrong time.
- Statistics readers rely on `priv->statistics.lock`; any future fields added outside the lock would be racy.
- `sram` allows arbitrary SRAM offsets and lengths stored in `priv`, so validation depends on transport read behavior and debugfs access control.
- `fw_restart` intentionally triggers firmware error handling and toggles a global module parameter temporarily; misuse can disrupt active connections.
- The mac80211 symlink cleanup is explicitly noted as not robust and relies on opmode/mac80211 teardown ordering.

## Test/Build Signals

- Build signals include successful compilation with `CONFIG_IWLWIFI_DEBUGFS`; optional `CONFIG_IWLWIFI_DEBUG` builds should include the `log_event` file and TX failure reason strings.
- Smoke-test signals include debugfs directory creation with expected `data`, `debug`, and `rf` files and correct file permissions.
- Runtime read tests should verify non-live files such as `status`, `temperature`, `nvm`, and live-gated files such as `sram` and uCode statistics return expected data or documented errnos.
- Runtime write tests should verify threshold parsing for `missed_beacon` and `plcp_delta`, calibration disable bit updates, RX handler counter reset, sleep override validation, and uCode tracing start/stop.
- Firmware interaction signals include successful `REPLY_ECHO`, statistics refreshes, event log dumps when debug is enabled, RF reset request counters changing, and TX FIFO flush not running under RF kill.
