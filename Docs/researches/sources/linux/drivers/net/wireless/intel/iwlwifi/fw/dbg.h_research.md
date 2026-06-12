# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/dbg.h

## Purpose
`dbg.h` declares the firmware runtime debug API and small inline helpers used by the rest of iwlwifi to decide when to start, stop, or collect debug data. It bridges firmware TLV trigger definitions, runtime dump state, device capabilities, and debug recording control.

## Important APIs/data structures
- `struct iwl_fw_dump_desc` wraps a trigger descriptor plus its variable-length payload for legacy WRT dumps.
- `struct iwl_fw_dbg_params` stores DBGC register values needed to restore recording.
- Public functions include dump collection (`iwl_fw_dbg_collect*`, `iwl_fw_dbg_error_collect`, `iwl_fw_dbg_ini_collect`), debug configuration (`iwl_fw_start_dbg_conf`), recording control, timestamp marker control, D3 debug readout, error log dumping, and assertion disabling.
- Trigger helpers: `iwl_fw_dbg_trigger_enabled()`, `iwl_fw_dbg_get_trigger()`, `iwl_fw_dbg_trigger_on()`, and `iwl_fw_dbg_trigger_simple_stop()`.
- Capability helpers: `iwl_fw_dbg_is_d3_debug_enabled()` and `iwl_fw_dbg_is_paging_enabled()`.
- Error-table address setters update transport debug table addresses from ALIVE responses.

## Control flow
Callers normally check a firmware debug trigger with `iwl_fw_dbg_trigger_on()` or `iwl_fw_dbg_trigger_simple_stop()`. The helper rejects INI-enabled transports, missing trigger TLVs, VIF mismatches, no-collect-window repeats, and stop-conf mismatches before returning a trigger to collect.

Timestamp helpers are enabled only with debugfs support. They cancel, suspend, or resume delayed timestamp marker work around runtime suspend/resume and dump collection. Error collection helpers send either synchronous dump work or INI time-point notifications depending on transport debug mode.

## Dependencies
- Includes runtime, IO, PRPH, firmware file layout, dump layout, and debug TLV command headers.
- Uses Linux workqueues, cfg80211 `wireless_dev`, jiffies/time helpers, and bit operations.
- Depends on firmware capability bits from `img.h` and debug TLVs from `file.h`.

## Integration points
- `dbg.c` implements most declarations.
- `debugfs.c` exposes selected collection and timestamp APIs to debugfs.
- `init.c` initializes dump workers and calls debugfs registration.
- Other driver paths can use trigger helpers to gate collection without knowing the dump implementation.

## Risks
- Trigger helper macros use `BUILD_BUG_ON()` for constant IDs; callers must pass valid compile-time trigger IDs.
- The no-collect window mutates `fwrt->dump.non_collect_ts_start[]` without broad context in this header, so incorrect caller concurrency could change trigger suppression behavior.
- D3 and paging enable helpers combine firmware capability, transport family, current image, and allocation state; callers must not assume a single capability bit is sufficient.

## Test/build signals
- Header consumers should compile with and without `CONFIG_IWLWIFI_DEBUGFS`.
- Sparse/build checks should catch invalid trigger constants and missing prototypes.
- Runtime signals are expected trigger suppression messages, correct D3 data inclusion only when capability and ops allow it, and paging dump availability only after paging allocation.
