# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/debug.c

## Purpose
This file implements iwlegacy debugfs support and traffic accounting. It exposes driver state, queues, EEPROM, SRAM, channels, interrupt counts, firmware statistics, calibration state, and selected debug controls to userspace when debugfs support is enabled.

## Important APIs/Data Structures
- `il_update_stats()` records TX/RX management, control, and data packet counters into `struct traffic_stats`; it is exported with `EXPORT_SYMBOL`.
- `il_dbgfs_register()` creates debugfs directories and files for a device; `il_dbgfs_unregister()` removes them recursively. Both are exported.
- File-operation generator macros (`DEBUGFS_READ_FILE_OPS`, `DEBUGFS_WRITE_FILE_OPS`, `DEBUGFS_READ_WRITE_FILE_OPS`) define `struct file_operations` instances around per-file read/write functions.
- Debugfs read handlers include `il_dbgfs_tx_stats_read()`, `il_dbgfs_rx_stats_read()`, `il_dbgfs_sram_read()`, `il_dbgfs_stations_read()`, `il_dbgfs_nvm_read()`, `il_dbgfs_channels_read()`, `il_dbgfs_status_read()`, `il_dbgfs_interrupt_read()`, `il_dbgfs_qos_read()`, `il_dbgfs_tx_queue_read()`, `il_dbgfs_rx_queue_read()`, `il_dbgfs_sensitivity_read()`, and `il_dbgfs_chain_noise_read()`.
- Write handlers include traffic/interrupt clearing, SRAM offset selection, HT40 disabling, ucode stats clearing, missed-beacon threshold setting, forced reset, and watchdog timeout updates.

## Control Flow
Traffic accounting classifies frames by the IEEE 802.11 frame-control type and subtype, then increments the relevant TX or RX counter. Debugfs read paths allocate or use a temporary buffer, format current `il_priv` state with `scnprintf()`, return it via `simple_read_from_buffer()`, and free dynamic buffers. Write paths copy short user inputs, parse numeric values with `sscanf()`, and update driver state or issue actions such as `il_send_stats_request()`, `il_force_reset()`, or `il_setup_watchdog()`.

## Dependencies
- Includes Linux IEEE 802.11 helpers, export support, mac80211, and local `common.h`.
- Relies on `struct il_priv`, `struct traffic_stats`, status bits, queue structures, calibration structures, `il_debugfs_ops`, and helper APIs declared in `common.h`.
- Uses kernel debugfs, user-copy, allocation, formatting, and simple file-buffer helpers.

## Integration Points
- Registered under `il->hw->wiphy->debugfsdir`, with subdirectories `data`, `rf`, and `debug`.
- Uses hardware-specific `il->debugfs_ops` callbacks for ucode RX/TX/general statistics and `il->ops->dump_fh()` for flow-handler register dumps.
- Exposes control toggles that affect runtime behavior: HT40 disable, sensitivity/chain-noise/tx-power calibration disable booleans, missed-beacon threshold, watchdog timeout, and forced reset.
- Reads EEPROM through `il_eeprom_query16()` and SRAM through `il_read_targ_mem()`.

## Risks
- Buffer sizing is manually estimated for many debugfs outputs; state growth can risk truncation or allocation pressure.
- Several debugfs writes affect live runtime behavior and must be used only with expected locking and association constraints.
- SRAM reads can request large dumps based on user-provided length and target internal memory offsets.
- Some state snapshots are read without comprehensive locking, so debug output may be transient or inconsistent under heavy device activity.

## Test/Build Signals
- Build with `CONFIG_IWLEGACY_DEBUGFS` to compile this file and validate all debugfs operation symbols.
- Runtime validation includes presence of debugfs files, readable TX/RX stats, queue/status/channel/NVM dumps, working clear operations, and safe unregister on driver removal.
- Additional signals include successful firmware-stat callbacks for both 3945/4965 debugfs implementations and correct behavior when `il->txq` or geographic channel setup is not ready.
