# Research: sources/linux/drivers/scsi/qedf/qedf_dbg.h

## Purpose

`qedf_dbg.h` defines QEDF diagnostic interfaces: log masks, debug context state, logging macros, GRC dump helper prototypes, sysfs binary attribute descriptors, and debugfs operation declarations. It is the shared contract between the core driver, sysfs diagnostics, and optional debugfs support.

## Important APIs and Data Structures

- `QEDF_LOG_*` masks partition logging by default/info/discovery/LL2/connection/events/timers/middle-path/SCSI-TM/unsolicited/I/O/multiqueue/BSG/debugfs/lport/ELS/NPIV/session/TID categories, plus notice and warning bits.
- `struct qedf_dbg_ctx` stores the SCSI host number, PCI device, and, under `CONFIG_DEBUG_FS`, the per-host debugfs dentry.
- `QEDF_ERR`, `QEDF_WARN`, `QEDF_NOTICE`, and `QEDF_INFO` inject `__func__` and `__LINE__` into the logging implementations.
- `struct sysfs_bin_attrs` describes NULL-terminated binary sysfs attribute lists.
- `struct qedf_debugfs_ops` and `struct qedf_list_of_funcs` describe debugfs file names and optional operation tables.
- `qedf_dbg_fileops()` and `qedf_dbg_fileops_seq()` generate regular and seq-file `file_operations` initializers for debugfs files.

## Control Flow

This header has no runtime flow, but its macros determine how diagnostic calls dispatch. Logging macros call the corresponding implementation with source-location metadata. Under `CONFIG_DEBUG_FS`, debugfs setup/teardown prototypes and file-operation macros are visible; without that config, only the non-debugfs declarations remain available through the implementation file's stubs.

## Dependencies

The header depends on Linux types, kernel/compiler/string/PCI/delay/fs headers, SCSI transport, and QED common interface headers. It intentionally forward-declares `struct Scsi_Host` for sysfs/uevent helper prototypes.

## Integration Points

- Included by `qedf.h`, so most driver files inherit the logging macros and debug declarations.
- Implemented by `qedf_dbg.c` for logging, GRC, uevent, and sysfs helpers.
- Extended by `qedf_debugfs.c` for debugfs file creation and read/write/seq operations.
- `qedf_attr.c` uses the sysfs and GRC declarations from this header.

## Risks

- `QEDF_TRACK_CMD_LIST` overlaps mask bits with `QEDF_TRACK_TID`, intentionally combining tracking modes; consumers must treat it as a composite bit pattern.
- Debugfs declarations are conditionally compiled, so callers must be guarded or rely on compatible stubs when `CONFIG_DEBUG_FS` is disabled.
- The macros accept a parameter named `pdev`, but the argument is actually a `struct qedf_dbg_ctx *`; misleading naming can confuse maintainers.

## Test/Build Signals

- Build with and without `CONFIG_DEBUG_FS` is the main signal for conditional declarations and stubs.
- Format-check annotations on logging prototypes should catch mismatched format arguments.
- Runtime debugfs and sysfs diagnostics should reflect changes to `qedf_debug` masks and correctly include PCI/host metadata in logs.
