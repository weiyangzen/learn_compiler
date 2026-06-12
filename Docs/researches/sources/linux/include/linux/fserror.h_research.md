# Research: sources/linux/include/linux/fserror.h

## Purpose
`fserror.h` defines a common mechanism for reporting filesystem I/O, metadata, and data-loss errors to a superblock-level error reporter.

## Important APIs/Data Structures
`enum fserror_type` distinguishes buffered read/write, direct I/O read/write, data loss, and metadata errors. `struct fserror_event` carries work item, superblock, inode, position, length, error type, and negative errno. APIs include `fserror_mount()`, `fserror_unmount()`, `fserror_report()`, and inline wrappers for I/O, data lost, file metadata, superblock metadata, and shutdown.

## Control Flow
Filesystems initialize reporting at mount, call a wrapper when an error is detected, and the event is delivered through the superblock's `report_error` operation. Unmount tears down reporting state.

## Dependencies
The file references `struct super_block`, `struct inode`, `struct work_struct`, `loff_t`, `gfp_t`, and errno values supplied by includers.

## Integration Points
`struct super_operations.report_error` in `super_types.h` is the main callback. Buffered/direct I/O paths and metadata validation code can report through this API.

## Risks
Errors must use negative errno values and accurate ranges. Reporting during shutdown or memory pressure depends on the supplied `gfp_t`.

## Test/Build Signals
Builds including new superblock error hooks, fault-injected read/write/metadata errors, and mount/unmount lifecycle tests provide coverage.
