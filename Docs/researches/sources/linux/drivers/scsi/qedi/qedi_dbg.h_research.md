# Research: sources/linux/drivers/scsi/qedi/qedi_dbg.h

## Purpose

`qedi_dbg.h` defines qedi logging masks, the debug context, logging macros, and the debugfs registration interface shared by qedi source files.

## Important APIs/Data Structures

- `struct qedi_dbg_ctx` carries `host_no`, `pdev`, and, under `CONFIG_DEBUG_FS`, the per-host debugfs dentry.
- `QEDI_LOG_*` constants classify logging by driver area: discovery, LL2, connection, SCSI task management, unsolicited events, I/O, UIO, TID tracking, warnings, notices, and others.
- `QEDI_ERR`, `QEDI_WARN`, `QEDI_NOTICE`, and `QEDI_INFO` capture `__func__` and `__LINE__` and delegate to the C logging functions.
- `struct qedi_list_of_funcs` maps textual debugfs commands to callbacks.
- `struct qedi_debugfs_ops` describes debugfs files and their command tables.
- `qedi_dbg_fileops()` and `qedi_dbg_fileops_seq()` generate `struct file_operations` initializers for command-style and seqfile-style debugfs files.

## Control Flow

The header has macro-based control flow. Calls to the logging macros expand into function calls with source metadata. Debugfs file operation macros expand into static initializers whose callbacks are implemented in `qedi_debugfs.c`.

## Dependencies

The header includes kernel type, PCI, filesystem, SCSI transport, and QED common headers. It declares external `qedi_dbg_log`, so compilation depends on another qedi source defining the module parameter.

## Integration Points

- `qedi.h` includes this header, making logging available to most qedi sources.
- `qedi_dbg.c` implements the declared logging functions.
- `qedi_debugfs.c` implements `qedi_dbg_host_init()`, `qedi_dbg_host_exit()`, `qedi_dbg_init()`, and `qedi_dbg_exit()`.
- `qedi_gbl.h` exports debugfs operation arrays so main driver setup can register per-host debugfs files.

## Risks

- Log mask bits are global; enabling broad masks such as I/O or TID can generate heavy output.
- `QEDI_TRACK_CMD_LIST` overlaps `QEDI_TRACK_TID` by design, so mask interpretation needs care.
- Debugfs structs are visible even when debugfs is not built, but the `bdf_dentry` field is conditional.

## Test/Build Signals

- Any qedi object that logs through the macros tests prototype compatibility with `qedi_dbg.c`.
- Debugfs-enabled builds validate the file operation initializer macros against the implemented callbacks.
- Runtime logging should show function and line information produced by these macros.
