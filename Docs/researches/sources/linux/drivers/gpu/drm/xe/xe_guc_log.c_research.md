# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_log.c

## Purpose
Manages the GuC log buffer, captures snapshots, prints logs in human-readable ASCII85 or LFD binary formats, and tracks GuC log buffer overflow counters.

## Important APIs/Data Structures
- `xe_guc_log_init()` allocates and clears the GuC-visible log BO and stores the module log level.
- `xe_guc_log_snapshot_capture()`, `xe_guc_log_snapshot_print()`, and `xe_guc_log_snapshot_free()` manage chunked host snapshots.
- `xe_guc_log_print()`, `xe_guc_log_print_lfd()`, and `xe_guc_log_print_dmesg()` expose diagnostics.
- `xe_guc_check_log_buf_overflow()` samples overflow counters.
- Internal `struct guc_lic_save` stores log init config and entry metadata for LFD output.

## Control Flow
Initialization allocates a managed system/GGTT BO sized by log configuration macros, clears it, and records the log level. Snapshot capture allocates a metadata object plus 2 MiB chunks, copies the mapped BO into chunks, records firmware versions/path, kernel time, and a GuC timestamp if forcewake succeeds. Standard printing emits metadata and ASCII85 blob data. LFD printing parses GuC log state headers and LIC data, emits an LFD file header, firmware/KMD init records, log event data, and crash dump data if present. Overflow checking compares sampled 4-bit counters and compensates wraparound.

## Dependencies
Depends on GuC log/LFD ABI headers, Xe BO and map helpers, forcewake, MMIO, devcoredump-related printing helpers, module parameters, DRM managed allocation, DRM printers, and Linux fault-injection support.

## Integration Points
Debugfs calls the print functions. GuC CT dead-state handling captures snapshots atomically. Devcoredump paths can retain snapshots. GuC load parameters use the BO address and log level defined in related code.

## Risks
Snapshot allocation can fail under memory pressure and has separate atomic/non-atomic constraints. LFD parsing assumes the state header markers and buffer offsets are consistent. Crash dump zero checking only inspects one contiguous view and must respect chunk boundaries. Large logs can create heavy debugfs output.

## Test/Build Signals
`ALLOW_ERROR_INJECTION(xe_guc_log_init, ERRNO)` supports probe failure testing. Runtime signals include successful GuC log allocation, debugfs log dumps, LFD decoder compatibility, devcoredump snapshots, and overflow notices when counters change.
