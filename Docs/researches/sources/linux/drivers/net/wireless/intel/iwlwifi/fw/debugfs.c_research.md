# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/debugfs.c

## Purpose
`debugfs.c` exposes firmware runtime debug controls and status through debugfs. It lets developers trigger dumps, configure host-event severities, schedule timestamp markers, send raw host commands, and inspect firmware version/capability information.

## Important APIs/data structures
- Macro-generated debugfs file operations wrap per-file read/write handlers with private buffers and `struct iwl_fw_runtime *` context.
- `iwl_dbgfs_fw_dbg_collect_write()` triggers user-initiated firmware debug collection.
- `iwl_dbgfs_enabled_severities_write()` sends `HOST_EVENT_CFG`.
- `iwl_fw_trigger_timestamp()` and `iwl_fw_timestamp_marker_wk()` manage periodic marker commands.
- `iwl_dbgfs_send_hcmd_write()` parses hex-encoded `struct hcmd_write_data` and sends arbitrary host commands.
- `iwl_dbgfs_fw_info_seq_*()` implements a seq_file view of selected capabilities and command/notification versions.
- `iwl_fwrt_dbgfs_register()` creates all debugfs files for a firmware runtime.

## Control flow
Registration initializes delayed timestamp work and creates `timestamp_marker`, `fw_info`, `send_hcmd`, `enabled_severities`, `fw_dbg_collect`, `fw_dbg_domain`, and `fw_ver` files. The wrapper macros allocate a per-open data object, run the concrete read or write function, and free private data on release.

Writes to `fw_dbg_collect` first verify firmware is running, trigger the user INI time point, then call legacy collection. Timestamp writes parse a delay in seconds, cancel existing work, and schedule periodic marker command sends. Raw host command writes validate the hex buffer size, decode command ID/flags/length, verify payload length, send through op-mode callbacks, and free a response if requested.

## Dependencies
- Debugfs/seq_file/simple buffer helpers from Linux.
- Firmware debug APIs from `dbg.h`, command metadata from `api/commands.h`, and command name lookup through the transport.
- Op-mode `fwrt->ops->send_hcmd` callback for host commands not sent directly through transport.

## Integration points
- Called by `iwl_fw_runtime_init()` through `iwl_fwrt_dbgfs_register()`.
- Timestamp marker functions are declared in `dbg.h` and controlled by suspend/resume helpers there.
- The `fw_info` output reflects `fw->ucode_capa.cmd_versions` and selected regulatory-related capabilities.

## Risks
- `send_hcmd` intentionally allows arbitrary command injection through debugfs; it is powerful and must remain debug-only.
- Hex command parsing relies on exact size matching; malformed input returns errors but still exercises allocation paths.
- Wrapper read buffers are fixed-size per file, so new readers must size buffers conservatively.
- Several files are created write-only even when read handlers exist in code; mode changes would expose additional behavior.

## Test/build signals
- Build only when `CONFIG_IWLWIFI_DEBUGFS` includes this file; companion header stubs must cover disabled builds.
- Manual debugfs tests should verify dump triggering, marker scheduling/canceling, `fw_ver` output, and `fw_info` seq iteration over all command versions.
- Error tests should cover non-running firmware for dump/raw hcmd writes, malformed hex input, missing `send_hcmd` op, and `CMD_WANT_SKB` response freeing.
