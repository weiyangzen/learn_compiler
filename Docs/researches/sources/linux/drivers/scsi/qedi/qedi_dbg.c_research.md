# Research: sources/linux/drivers/scsi/qedi/qedi_dbg.c

## Purpose

`qedi_dbg.c` implements the qedi logging backend used by the driver-wide `QEDI_ERR`, `QEDI_WARN`, `QEDI_NOTICE`, and `QEDI_INFO` macros. It formats messages with PCI device name, source function, source line, and SCSI host number where available.

## Important APIs/Data Structures

- `qedi_dbg_err()` always emits an error message through `pr_err`.
- `qedi_dbg_warn()` emits through `pr_warn` only when `qedi_dbg_log` includes `QEDI_LOG_WARN`.
- `qedi_dbg_notice()` emits through `pr_notice` only when `qedi_dbg_log` includes `QEDI_LOG_NOTICE`.
- `qedi_dbg_info()` emits through `pr_info` only when `qedi_dbg_log` includes the requested level bit.
- `struct qedi_dbg_ctx` supplies `pdev` and `host_no` for message prefixes.
- `struct va_format` is used so variable arguments can be forwarded to printk safely.

## Control Flow

Each function starts a `va_list`, wraps it in `struct va_format`, checks any relevant log-mask bit, prints either a device-qualified or fallback prefix, then ends the `va_list`. The error path has no mask gate, while warning, notice, and info paths can return without printing.

## Dependencies

This file depends on `qedi_dbg.h` for the debug context, mask constants, and global `qedi_dbg_log`. It also uses kernel printk APIs and `dev_name(&pdev->dev)` when a PCI device is available.

## Integration Points

- All listed qedi implementation files call these functions through macros from `qedi_dbg.h`.
- Runtime verbosity is controlled by the `qedi_dbg_log` module parameter defined outside this file.
- Debugfs operations use `QEDI_INFO` for their own state changes, so debugfs observability also depends on these routines.

## Risks

- `qedi_dbg_err()` prints regardless of log mask, so high-frequency error sites can flood logs.
- Passing a partially initialized `qedi_dbg_ctx` still prints, but with fallback PCI text if `pdev` is missing.
- Because the functions receive source function and line from macros, direct calls without useful metadata would reduce traceability.

## Test/Build Signals

- Build success confirms all logging function prototypes match `qedi_dbg.h`.
- Runtime signals are kernel log lines prefixed with either the PCI device name and host number or `[0000:00:00.0]`.
- Changing `qedi_dbg_log` should immediately affect warn, notice, and info output but not error output.
