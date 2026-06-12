# Research: sources/linux/drivers/net/wireless/ti/wl18xx/debugfs.c

## Purpose
Registers wl18xx-specific debugfs files for firmware statistics, binary configuration export, firmware statistics clearing, radar debug controls, and dynamic firmware trace control.

## Important APIs and Data Structures
- Uses `WL18XX_DEBUGFS_FWSTATS_FILE` and `_ARRAY` wrappers around wlcore debugfs macros for fields in `struct wl18xx_acx_statistics`.
- `conf_read` emits a binary config image consisting of `wlcore_conf_header`, `wl->conf`, and `priv->conf`.
- Write handlers include `clear_fw_stats_write`, `radar_detection_write`, `dynamic_fw_traces_write`, and optional `radar_debug_mode_write`.
- `wl18xx_debugfs_add_files` creates the module directory, `fw_stats` subtree, and per-feature files.

## Control Flow
At debugfs initialization, `wl18xx_debugfs_add_files` creates directories and registers many generated firmware-stat files. Reads are served from current driver state or debugfs macro helpers. Writes parse user input, take `wl->mutex`, check that the device is on where needed, runtime-resume hardware for commands, send ACX/firmware commands, then autosuspend.

## Dependencies
- Depends on wlcore debugfs macros and helpers, wlcore state/mutex/PM conventions, and wl18xx ACX/command helpers.
- Optional radar debug mode is compiled only under `CONFIG_CFG80211_CERTIFICATION_ONUS`.

## Integration Points
`wl18xx_ops.debugfs_init` points to `wl18xx_debugfs_add_files`. Firmware statistics layout comes from `acx.h` and length is set in `main.c`. Radar debug interacts with DFS/radar command and event behavior; dynamic traces updates firmware via `wl18xx_acx_dynamic_fw_traces`.

## Risks
- The large generated stat list must stay synchronized with `struct wl18xx_acx_statistics`; stale field names break builds and stale ordering can mislead operators.
- Debugfs writes run commands only when `WLCORE_STATE_ON`; writes while off may update cached values without touching firmware.
- Vendor/certification radar controls can affect DFS behavior and should remain guarded.
- `conf_read` exports binary config without checksum calculation, matching existing behavior but not a validated config image.

## Test/Build Signals
- Build validates all statistics field names and optional certification compilation.
- Runtime signals include presence of debugfs entries, readable stats/config, successful clear stats, dynamic trace updates, and radar debug command return codes.
