# Research: sources/linux/drivers/infiniband/hw/hfi1/debugfs.h

## Purpose

This header provides the debugfs helper macros and public debugfs lifecycle declarations for the HFI1 driver. It also supplies no-op inline fallbacks when debugfs support is not configured.

## Important APIs/Data Structures

- `DEBUGFS_SEQ_FILE_OPS(name)` defines a `struct seq_operations` from local `_name_seq_*` functions.
- `DEBUGFS_SEQ_FILE_OPEN(name)` defines an open helper that calls `seq_open()` and copies `inode->i_private` into `seq->private`.
- `DEBUGFS_FILE_OPS(name)` defines the standard seq-file `struct file_operations`.
- Public functions are `hfi1_dbg_ibdev_init()`, `hfi1_dbg_ibdev_exit()`, `hfi1_dbg_init()`, and `hfi1_dbg_exit()`.

## Control Flow

There is no independent runtime control flow. The macros expand inside `debugfs.c` and `fault.c` after each seq-file callback set is defined. With `CONFIG_DEBUG_FS` disabled, all public debugfs lifecycle calls compile to empty inline functions.

## Dependencies

- Requires Linux seq_file/file operation types in compilation units that use the macros.
- Depends on `CONFIG_DEBUG_FS` to choose real declarations or no-op inline implementations.
- Forward-declares `struct hfi1_ibdev` to avoid pulling in the full HFI1 device definition.

## Integration Points

- `debugfs.c` uses the macros for most HFI1 seq files.
- `fault.c` uses the same macros for fault statistics.
- Driver initialization and teardown code can call the public lifecycle functions unconditionally because the header handles the disabled-debugfs case.

## Risks

- Macro users must define exactly named `_name_seq_start`, `_name_seq_next`, `_name_seq_stop`, and `_name_seq_show` functions before expansion.
- The open macro assumes `inode->i_private` is the correct object for `seq->private`; mismatched `debugfs_create_file()` private data will propagate to every show callback.
- Disabled debugfs builds skip all visibility and maintenance endpoints, so code must not depend on debugfs side effects.

## Test/Build Signals

- Build both debugfs-enabled and debugfs-disabled configurations to cover real declarations and no-op fallbacks.
- Runtime signal in debugfs builds is creation of the HFI1 root and per-device debugfs files.
