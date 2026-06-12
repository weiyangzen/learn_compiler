# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/dbg.c

## Purpose
`dbg.c` implements firmware runtime debug collection for iwlwifi. It builds legacy firmware error dumps and newer INI/TLV-driven dumps, reads device FIFOs/registers/memory/monitor buffers, coordinates delayed dump workers, emits Linux device coredumps, and controls firmware debug recording around collection.

## Important APIs/data structures
- Exported collection APIs: `iwl_fw_dbg_collect_desc()`, `iwl_fw_dbg_error_collect()`, `iwl_fw_dbg_collect()`, `iwl_fw_dbg_collect_trig()`, and `iwl_fw_dbg_ini_collect()`.
- Exported configuration/control APIs: `iwl_fw_start_dbg_conf()`, `iwl_fw_dbg_stop_sync()`, `iwl_fw_dbg_stop_restart_recording()`, `iwl_fw_send_timestamp_marker_cmd()`, `iwl_fw_disable_dbg_asserts()`, `iwl_fw_dbg_clear_monitor_buf()`, and `iwl_fw_dbg_read_d3_debug_data()`.
- `struct iwl_fw_dump_ptrs` carries firmware-runtime and transport dump buffers before they are copied into a scatterlist for `dev_coredumpsg()`.
- Legacy dump records use `struct iwl_fw_error_dump_file` and `struct iwl_fw_error_dump_data`; INI records use `struct iwl_fw_ini_dump_entry`, `struct iwl_fw_ini_error_dump_*`, and region ops selected from `iwl_dump_ini_region_ops`.
- `struct iwl_fw_dbg_params` preserves DBGC registers while recording is stopped.

## Control flow
Legacy collection starts when a trigger creates or receives an `iwl_fw_dump_desc`, reserves a free `fwrt->dump.wks[]` bit in `active_wks`, and queues `iwl_fw_error_dump_wk()`. The worker calls optional op-mode `dump_start`, then `iwl_fw_dbg_collect_sync()`, then optional `dump_end`.

`iwl_fw_dbg_collect_sync()` validates that the worker is still active, the device is enabled, and the bus is usable. It stops debug recording, selects legacy or INI dump generation based on `iwl_trans_dbg_ini_valid()`, restarts recording, optionally sends `FW_DUMP_COMPLETE_CMD`, frees trigger-owned memory, and clears the worker bit.

Legacy dump generation uses `iwl_fw_error_dump_file()` to size and fill firmware-runtime sections such as device info, trigger info, FIFOs, paging data, D3 data, PRPH/radio registers, and configured memory segments. It appends transport-provided dump data from `iwl_trans_dump_data()` and publishes the combined scatterlist with `dev_coredumpsg()`.

INI dump generation builds a list of variable-sized dump entries. Region-specific iterators and size helpers handle PRPH MAC/PHY ranges, CSR/config registers, device memory, paging, monitor DRAM/SMEM/DBGI, TXF/RXF, error tables, FW packets, special memory, and IMR. `iwl_dump_ini_file_gen()` adds dump header/info/trigger data and selected regions, then `iwl_fw_error_ini_dump()` copies the list into a scatterlist coredump.

Recording control uses either `DBGC_SUSPEND_RESUME` firmware commands when supported or direct DBGC/monitor register manipulation on older devices. Timestamp markers are sent before suspend when supported so host and firmware logs can be correlated.

## Dependencies
- Transport IO and dump hooks: `iwl_trans_*`, `iwl_read_prph*`, `iwl_write_prph*`, `iwl_read32`, `iwl_force_nmi()`.
- Firmware/runtime definitions from `runtime.h`, `dbg.h`, `error-dump.h`, `file.h`, `api/dbg-tlv.h`, and command headers.
- Linux coredump/scatterlist/workqueue/vmalloc/DMA helpers.
- Optional sanitizers in `fwrt->sanitize_ops` for TXF and memory dumps.

## Integration points
- Called from runtime initialization via dump work created in `init.c`.
- Debugfs user trigger in `debugfs.c` calls `iwl_fw_dbg_collect()`.
- Assertion/error paths call `iwl_fw_dbg_error_collect()` or use `iwl_dump_desc_assert`.
- INI TLV time-point code feeds `iwl_fw_dbg_ini_collect()` with `struct iwl_fwrt_dump_data`.
- Transport code provides device-family-specific dump data and monitor state.

## Risks
- Dump sizing must match filled data exactly; mistakes corrupt coredump layout or scatterlist copies.
- Register/FIFO reads require NIC access and can fail or hang on a dead bus; the code has explicit dead/enabled checks but device state races remain sensitive.
- Trigger occurrence counters and `active_wks` are shared state; incorrect locking or bit handling can drop dumps or leak descriptors.
- Sanitization hooks must cover sensitive memory consistently because dumps may include firmware/device memory.
- INI region parsing is highly TLV/version dependent; adding region types requires matching size, range, and fill operations.

## Test/build signals
- Compile coverage should include both `CONFIG_IWLWIFI_DEBUGFS` and non-debugfs builds because recording state changes are partly conditional.
- Runtime smoke signals are successful devcoredump creation, absence of "dump trigger data is not set", and no `-EBUSY` storms from `active_wks`.
- Hardware/error-path testing should cover legacy WRT and INI-enabled firmware, monitor-only triggers, forced NMI triggers, D3 debug data, and firmware dump-complete capability.
