# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_trace.c

## Purpose
`pvr_fw_trace.c` manages firmware trace buffers, trace control state, init-time trace-mask configuration, log-type updates, and debugfs readers for firmware trace output.

## Important APIs/data structures
Exported APIs are `pvr_fw_trace_init()`, `pvr_fw_trace_fini()`, and `pvr_fw_trace_debugfs_init()`. It uses `struct pvr_fw_trace`, `struct pvr_fw_trace_buffer`, FWIF `rogue_fwif_tracebuf`, `rogue_fwif_tracebuf_space`, and local `struct pvr_fw_trace_seq_data` for debugfs snapshot iteration.

## Control flow
Initialization allocates one firmware trace buffer per firmware thread with `PVR_BO_FW_NO_CLEAR_ON_RESET`, loads the initial group mask from the `init_fw_trace_mask` module parameter, creates the firmware trace-control object, and wires buffer firmware addresses into control entries. Debugfs `trace_mask` updates validate masks, update the control object's `log_type`, and sends a KCCB log-type update command. Trace file open snapshots the firmware-written ring buffer and assert data, then seq operations parse valid IDs, timestamps, and parameters into formatted lines.

## Dependencies
The file depends on firmware object allocation, KCCB command submission/completion, reset synchronization, DRM debugfs/file helpers, module parameters, Rogue FWIF log type definitions, and generated/string-format tables from `pvr_rogue_fwif_sf.h`.

## Integration points
`pvr_fw_create_structures()` initializes trace state and embeds the trace-control firmware address in SYSINIT. Device debugfs setup calls `pvr_fw_trace_debugfs_init()`. Hard reset preserves trace buffers and control objects because they are created with `PVR_BO_FW_NO_CLEAR_ON_RESET`.

## Risks
Trace parsing is tolerant of invalid IDs but stops on corruption or assertion markers; format-table mismatches can produce invalid output. Debugfs reads snapshot memory without stopping firmware writes, so the snapshot avoids ongoing races but may capture partially written trace entries. Log-type updates expose fences to firmware through KCCB and must respect device-loss/reset locking. The module parameter is exposed only with debugfs but still stores an initial value unconditionally.

## Test/build signals
Build signals include debugfs conditional compilation, module parameter ops, and format-table symbols. Runtime signals include trace buffers visible as `trace_N`, writable `trace_mask`, valid mask rejection, successful KCCB log-type update completion, and stable trace output even while firmware continues writing.
