# Research: sources/linux/drivers/scsi/st.c

## Purpose
This file implements the Linux SCSI tape character driver. It registers the `st` SCSI driver and SCSI tape major, creates auto-rewind and non-rewind character devices for each tape mode, executes SCSI tape commands, manages driver/direct I/O buffers, implements read/write/open/close/ioctl semantics, handles tape positioning and partitions, exposes sysfs attributes and statistics, and cleans up on device removal.

## Important APIs/data structures
The central object is `struct scsi_tape` from `st.h`, with per-mode `struct st_modedef`, per-partition `struct st_partstat`, a `struct st_buffer`, and `struct scsi_tape_stats`. `st_template` is the SCSI driver registration. `st_fops` is the character-device operation table for read, write, unlocked ioctl, compat ioctl, open, flush, release, and noop llseek.

Important function groups include lifecycle (`init_st()`, `exit_st()`, `st_probe()`, `st_remove()`, `scsi_tape_release()`), reference management (`scsi_tape_get()`, `scsi_tape_put()`), SCSI execution (`st_do_scsi()`, `st_scsi_execute()`, `st_scsi_execute_end()`, `st_chk_result()`), open/read/write/flush/release paths, ioctl handling (`st_ioctl()`, `st_common_ioctl()`, `st_int_ioctl()`), positioning/partitioning (`get_location()`, `set_location()`, `find_partition()`, `switch_partition()`, `partition_tape()`), buffer management, and sysfs attribute callbacks.

## Control flow
Initialization validates module options, registers the `scsi_tape` class, reserves the SCSI tape character major range, and registers the SCSI driver. Probe accepts TYPE_TAPE devices, rejects incompatible OnStream signatures, allocates a tape buffer and `struct scsi_tape`, initializes defaults from `st_options.h`, assigns an IDR index, creates all mode/rewind cdevs and sysfs devices, and stores driver data on the SCSI device.

Open resolves the tape by minor, takes a reference and SCSI device reference, enforces single-open with `st_use_lock`, resumes runtime PM, ensures at least one page of buffer, resets per-open state, and calls `check_tape()`. `check_tape()` TEST_UNIT_READY loops for blocking opens, handles unit attention/new media, reads block limits and mode sense, detects write protection, initializes block size/buffer geometry, and applies per-mode default density/block/compression/buffering settings.

Reads and writes serialize on `STp->lock`. Common checks block access during error recovery, no media, undefined mode, unknown position after reset, invalid variable/fixed block sizes, and partition mismatches. Writes may use direct I/O or driver buffering, support fixed and variable blocks, flush pending async writes, handle EOM early warning, and update file/block position. Reads fill the buffer or direct-I/O mapping with READ_6, interpret filemark/EOM/ILI/sense conditions, deliver buffered bytes to user space, and advance EOF/EOD state.

Flush and release complete pending writes, write filemarks when needed, switch partitions, rewind auto-rewind devices, unlock automatically locked doors, normalize buffers, drop runtime PM, and release references. Ioctls handle MTIOCTOP operations, MTIOCGET status, MTIOCPOS, generic SCSI ioctls, compression, load/unload, locking, erase, rewind, spacing, seek, partition creation/switching, mode options, and fallback SCSI commands after flushing buffers.

## Dependencies
The file depends on Linux character devices, sysfs classes, IDR, mutex/spinlock/kref, user access, memory pages, blk-mq request execution, request mapping, runtime SCSI error blocking, mtio/cdrom ioctl definitions, SCSI command/sense/device/driver/host/ioctl APIs, and scatter-gather page pinning. It includes `st_options.h` and `st.h`.

## Integration points
The SCSI core calls `st_probe()` and `st_remove()` via `st_template`. User space integrates through `/dev/st*` and `/dev/nst*` character devices, MTIO ioctls, generic SCSI ioctls, and sysfs attributes under the `scsi_tape` class. The block layer is used internally only for SCSI request allocation, user-buffer mapping, asynchronous completion, and queue timeout/segment information.

## Risks
The driver has a large state machine around EOF/EOM, filemarks, buffered reads, async writes, and known tape position; small update mistakes can corrupt user-visible tape position or lose data. Direct I/O pins user pages and must unpin them on every path. `pos_unknown` after reset blocks most operations until positioning commands restore state. Many ioctls flush buffers first, so ordering changes can move tape unexpectedly. Vendor and drive quirks around page format, partitions, SILI, and immediate commands require conservative error handling.

## Test/build signals
Build signals include successful compilation with character device, sysfs, SCSI, mtio, compat ioctl, and page-pinning APIs. Runtime validation should cover probe/remove, all generated cdev names, single-open enforcement, blocking and nonblocking open with no tape, fixed and variable block reads/writes, buffered and direct I/O fallback, async write completion, filemark handling at close, rewind/non-rewind behavior, MTIOCGET/MTIOCPOS, spacing/seeking, load/unload, compression mode page changes, partition creation/switching, generic SCSI ioctl permission checks, sysfs option/stat reads, and reset recovery through `position_lost_in_reset`.
