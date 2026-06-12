# Research: sources/linux/drivers/scsi/scsi_logging.c

## Purpose

`scsi_logging.c` provides shared SCSI logging and formatting helpers. It formats device and command prefixes, CDB opcode names and bytes, sense headers and sense buffers, and command completion results. These helpers are used by the mid-layer, error handling, ioctl helpers, and drivers to produce consistent kernel log messages.

## Important APIs and Data Structures

- `sdev_prefix_printk()` prints a message associated with a `struct scsi_device` and optional name prefix.
- `scmd_printk()` prints a message associated with a `struct scsi_cmnd`, including disk name and request tag when available.
- `__scsi_format_command()` formats a CDB into a caller-provided buffer.
- `scsi_print_command()` logs a command CDB, using multi-line output for long CDBs.
- `scsi_print_sense_hdr()` logs a normalized `struct scsi_sense_hdr`.
- `__scsi_print_sense()` and `scsi_print_sense()` normalize and log raw sense data.
- `scsi_print_result()` logs mid-layer disposition, host byte, driver byte, and command age.

Internal helpers include `scsi_log_reserve_buffer()`, `scsi_log_release_buffer()`, `scmd_name()`, `sdev_format_header()`, `scsi_format_opcode_name()`, `scsi_format_extd_sense()`, `scsi_format_sense_hdr()`, `scsi_log_dump_sense()`, and `scsi_log_print_sense*()`.

## Control Flow

Most functions allocate a small atomic log buffer, append formatted fields with `scnprintf()` or `vscnprintf()`, call `dev_printk()` against the SCSI device object, and free the buffer.

Command formatting starts with `scsi_format_opcode_name()`. It handles variable-length CDBs by extracting the service action from bytes 8 and 9, otherwise deriving service action from byte 1. It asks `scsi_opcode_sa_name()` for opcode and service-action names, then falls back to numeric opcode/service-action formatting with vendor or reserved annotations. `__scsi_format_command()` appends the CDB bytes up to the command size or supplied length.

`scsi_print_command()` prints compact one-line CDBs for commands up to 16 bytes and multi-line hex dumps for longer CDBs.

Sense logging normalizes raw sense data with `scsi_normalize_sense()`. If normalization succeeds, it prints sense key, current/deferred and descriptor state, plus ASC/ASCQ text from `scsi_extd_sense_format()`. If normalization fails, it dumps raw sense bytes in 16-byte chunks.

`scsi_print_result()` builds a completion line from a mid-layer return string, host byte string, fixed `DRIVER_OK` driver byte text, and command age from `jiffies_at_alloc`.

## Dependencies

This file depends on SCSI debug string helpers from `scsi_dbg.h`, SCSI command/device/error definitions, kernel printk/dev_printk infrastructure, atomic allocation, jiffies, and hex dump formatting.

It is intentionally reusable by many SCSI source files and does not depend on queueing internals beyond request tag and disk-name lookup through `scsi_cmd_to_rq()`.

## Integration Points

- `scsi_debugfs.c` uses `__scsi_format_command()` for request dumps.
- `scsi_error.c` logs timeouts, recovery actions, sense data, and final results through these helpers.
- `scsi_ioctl.c` uses sense-header logging for internal ioctl commands.
- `scsi_lib.c` uses completion, command, and sense logging in normal I/O completion and retry paths.
- Drivers can use exported logging helpers for consistent SCSI-specific prefixes.

## Risks

- Logging helpers allocate with `GFP_ATOMIC`; allocation failure silently suppresses a log line.
- Buffers are fixed at 128 bytes for many paths, so long messages are truncated by `scnprintf()`.
- `scmd_printk()` assumes `scmd->device` is valid after checking only `scmd`; callers must not use it after command/device lifetime ends.
- Opcode and sense text depends on shared SCSI debug tables. Unknown values are logged numerically, which is safe but less descriptive.
- Long CDB logging emits multiple lines, which can interleave with other logs under heavy concurrency.

## Test/Build Signals

- Build coverage checks exported symbols against users in SCSI mid-layer and drivers.
- Runtime validation is mostly log inspection: known CDBs should show symbolic opcode names and bytes, unknown opcodes should show numeric fallback, and long CDBs should dump in chunks.
- Sense tests should cover fixed and descriptor formats, known ASC/ASCQ text, vendor-specific ASC/ASCQ fallback, and raw dump fallback for invalid sense data.
- Completion log tests should verify disposition, host byte, tag, disk name, and command age fields appear when available.
