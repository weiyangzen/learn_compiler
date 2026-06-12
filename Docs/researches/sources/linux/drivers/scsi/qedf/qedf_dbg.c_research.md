# Research: sources/linux/drivers/scsi/qedf/qedf_dbg.c

## Purpose

`qedf_dbg.c` implements the generic logging, GRC dump buffer, uevent, and sysfs binary-file helper functions declared by `qedf_dbg.h`. It is the common diagnostic support layer used by sysfs, debugfs, and the rest of the driver.

## Important APIs and Data Structures

- `qedf_dbg_err()`, `qedf_dbg_warn()`, `qedf_dbg_notice()`, and `qedf_dbg_info()` format driver messages with PCI device name, caller function, source line, and SCSI host number when available.
- `qedf_alloc_grc_dump_buf()` and `qedf_free_grc_dump_buf()` allocate/free a vmalloc-backed dump buffer.
- `qedf_get_grc_dump()` invokes `common->dbg_all_data()` on a QED device into an already allocated buffer.
- `qedf_uevent_emit()` sends a `KOBJ_CHANGE` uevent with a small environment string, currently supporting `QEDF_UEVENT_CODE_GRCDUMP`.
- `qedf_create_sysfs_attr()` and `qedf_remove_sysfs_attr()` iterate `struct sysfs_bin_attrs` arrays and create/remove binary files on `shost_gendev`.

## Control Flow

The logging functions all build a `va_format` from the varargs input. Error logs always print, while warn/notice/info logs first check `qedf_debug` against their mask or level. If a debug context and PCI device are available, output includes the device name and host number; otherwise it falls back to a placeholder PCI address.

The GRC helpers are deliberately thin. Allocation zeroes the requested buffer with `vzalloc`; dump retrieval refuses a missing buffer and delegates the actual data collection to QED common ops. Sysfs helpers walk a NULL-terminated descriptor array, issuing kernel sysfs create/remove calls for each binary attribute.

## Dependencies

This file depends on `qedf_dbg.h`, Linux printk/varargs formatting, vmalloc, SCSI host generic devices, kobject uevents, sysfs binary attributes, and QED common operations. It uses the global `qedf_debug` mask declared elsewhere.

## Integration Points

- `QEDF_ERR`, `QEDF_WARN`, `QEDF_NOTICE`, and `QEDF_INFO` macros in `qedf_dbg.h` route most driver diagnostics into these functions.
- `qedf_attr.c` uses the GRC dump and sysfs helper APIs for the `grcdump` binary file.
- `qedf_debugfs.c` relies on the same logging functions and `qedf_debug` mask exposed through debugfs.
- Firmware dump collection integrates through `struct qed_common_ops`.

## Risks

- `qedf_get_grc_dump()` receives `grcsize` but does not update or validate it; allocation and size management must be correct in the caller.
- `qedf_alloc_grc_dump_buf()` overwrites `*buf` without freeing an old allocation.
- `qedf_uevent_emit()` uses a fixed 40-byte environment string, so custom messages must fit or be truncated by `strscpy()`.
- Sysfs creation continues through the descriptor list after a failure and returns only the last return value, which can hide earlier errors if a later entry succeeds.

## Test/Build Signals

- Compile signals include format-string checking through the declarations in `qedf_dbg.h`.
- Runtime signals include log mask gating for warn/notice/info, successful GRC buffer allocation/free, QED `dbg_all_data()` success paths, and sysfs binary file creation/removal on SCSI host devices.
