# Research: sources/linux/drivers/s390/char/tape_proc.c

## Purpose
`tape_proc.c` provides the legacy `/proc/tapedevices` status view for s390 tape devices. It formats one row per possible tape index with bus ID, control-unit and device IDs, block size, tape state, current operation, and medium state.

## Important APIs/Data Structures
The file defines `tape_med_st_verbose[]`, a global `struct proc_dir_entry *tape_proc_devices`, and `seq_operations` for the proc file. It consumes `tape_find_device()`, `tape_state_verbose[]`, `tape_op_verbose[]`, and fields from `struct tape_device`.

## Control Flow
`tape_proc_init()` creates a seq-file proc entry named `tapedevices`. Iteration maps positions to tape indexes up to `256 / TAPE_MINORS_PER_DEV`. `tape_proc_show()` prints the header at position zero, obtains a referenced tape device for the current index, takes the ccw device lock, formats current state and pending operation if any, drops the lock, and releases the device. Cleanup removes the proc entry.

## Dependencies
The proc view depends on `proc_fs`, `seq_file`, the tape core lookup/reference contract, ccw device IDs, and the tape debug/state definitions in `tape.h`.

## Integration Points
`tape_core.c` calls `tape_proc_init()` and `tape_proc_cleanup()` during module load/unload. Userspace diagnostics can read `/proc/tapedevices` alongside sysfs tape attributes.

## Risks
The proc table scans a fixed minor-derived range rather than the list directly, so sparse indexes produce no rows. Formatting assumes the underlying device remains stable while referenced and locked. Any change to state or operation enum bounds must keep the verbose arrays in sync to avoid confusing output.

## Test/Build Signals
Build coverage requires `CONFIG_PROC_FS` support through the included APIs. Runtime signals include creation of `/proc/tapedevices`, a correct header, rows appearing for online tape devices, operation names updating while requests are queued, and disappearance of rows after offline/remove.
