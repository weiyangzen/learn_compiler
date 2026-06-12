# Research: sources/linux/drivers/scsi/sg.c

## Purpose

`sg.c` implements the Linux SCSI generic character driver. It exposes SCSI devices through `/dev/sg*` minors on `SCSI_GENERIC_MAJOR`, allowing user space to submit raw SCSI commands through the legacy read/write protocol, the `sg_io_hdr` v3 protocol, and `SG_IO` ioctls. The file also manages per-open reserved buffers, optional mmap/direct I/O paths, async notification, poll readiness, sysfs class devices, and optional `/proc/scsi/sg` diagnostic/configuration entries.

The driver is a bridge between user buffers and the block/SCSI midlayer: it validates and copies SCSI command descriptors from user space, allocates a block request, maps transfer buffers into the request, submits it asynchronously, and later returns status, sense data, residuals, and copied data to user space.

## Important APIs/data structures

- `Sg_device` is the per-SCSI-device object. It holds the `struct scsi_device`, sg minor index, char device, fd list, open/exclusive state, detach flag, wait queue, scatter-gather table limit, debug level, and device reference count.
- `Sg_fd` is per open file descriptor. It owns request slots (`req_arr[SG_MAX_QUEUE]`), the active request list, read wait queue, file mutex, request-list lock, async queue, default timeouts, command queueing flags, mmap/reserve-buffer state, and a reference count.
- `Sg_request` is a command instance. It stores the `sg_io_hdr_t`, sense buffer, transfer buffer descriptor, request/bio pointers, completion state (`done`), orphan state, and ownership marker for synchronous `SG_IO`.
- `Sg_scatter_hold` describes allocated or reserved data-transfer memory: page vector, page order, buffer length, scatter count, direct-I/O marker, and command opcode.
- `sg_fops` wires the user API: `sg_open`, `sg_release`, `sg_read`, `sg_write`, `sg_poll`, `sg_ioctl`, `sg_mmap`, and `sg_fasync`.
- Module/configuration APIs include module parameters `scatter_elem_sz`, `allow_dio`, and `def_reserved_size`; optional proc files `allow_dio`, `def_reserved_size`, `devices`, `device_strs`, `debug`, and `version`; and the SCSI class interface callbacks `sg_add_device`/`sg_remove_device`.

## Control flow

Device discovery starts in `init_sg`: it registers the char-device major range, registers the `scsi_generic` class, and registers `sg_interface` with the SCSI core. When a SCSI device appears, `sg_add_device` gets the device request queue, allocates a `cdev`, calls `sg_alloc` to assign an IDR minor and initialize `Sg_device`, registers the char device, creates the sysfs class member and `generic` symlink, then stores the `Sg_device` as driver data.

`sg_open` resolves the minor with `sg_get_dev`, pins the `scsi_device`, handles blocking or nonblocking exclusive-open rules, creates an `Sg_fd` with `sg_add_sfp`, builds the per-fd reserve buffer, and attaches it to `filp->private_data`. `sg_release` decrements open state, wakes blocked openers if exclusivity clears, and drops the fd reference so `sg_remove_sfp_usercontext` can clean requests, reserved pages, the SCSI-device reference, and module reference.

Write-side command submission has two entry paths. Legacy `sg_write` parses `struct sg_header`, derives command length and transfer direction, copies the CDB, fills an internal `sg_io_hdr_t`, and calls `sg_common_write`. New-format writes go through `sg_new_write`, which copies `sg_io_hdr_t`, validates interface id `'S'`, mmap/direct-I/O constraints, timeout, CDB pointer and size, and read-only command permissions before calling `sg_common_write`. `SG_IO` in `sg_ioctl_common` uses `sg_new_write` with `sg_io_owned = 1`, waits for completion, and immediately calls `sg_new_read`.

`sg_common_write` resets result fields, calls `sg_start_req`, sets request timeout and completion handler, bumps the fd reference for completion, and submits through `blk_execute_rq_nowait`. `sg_start_req` allocates a SCSI block request, copies the CDB into the SCSI command, chooses direct I/O versus reserved/indirect pages, maps user I/O with `blk_rq_map_user_io`, and records the `bio`.

Completion enters `sg_rq_end_io`. It reads SCSI result and residual, copies sense data, marks media change on selected unit-attention cases, frees the block request immediately, updates `done` and duration under the fd request lock, wakes readers and async listeners for normal completions, or schedules user-context cleanup for discarded orphans. Reads use `sg_get_rq_mark` to select a completed non-`SG_IO` request, optionally by pack id. `sg_new_read` returns v3 status and sense, while legacy `sg_read` constructs `struct sg_header` and copies data out with `sg_read_oxfer`.

Removal starts in `sg_remove_device`, which sets `detaching`, wakes open/read waiters, emits async hangup, removes sysfs/cdev state, and drops the device reference. Final destruction in `sg_device_destroy` removes block tracing, releases the queue reference, removes the IDR entry, and frees `Sg_device`.

## Dependencies

This file depends heavily on SCSI midlayer headers and helpers (`struct scsi_device`, `struct scsi_cmnd`, `scsi_alloc_request`, `scsi_ioctl`, `scsi_block_when_processing_errors`, sense helpers, command permission checks), the block layer (`struct request`, blk-mq allocation/free, request mapping/unmapping, block tracing, queue limits), character-device and VFS APIs, user-copy APIs, `idr`, krefs, wait queues, locks, workqueues, procfs, sysfs class/device APIs, and optional compat-ioctl support.

Important externally defined UAPI structures and constants come from `<scsi/sg.h>`, including `sg_io_hdr_t`, `sg_header`, `SG_IO`, request-table structures, transfer direction flags, and SG ioctl numbers.

## Integration points

The driver integrates with the SCSI core through `scsi_register_interface`, receiving add/remove callbacks for each `struct scsi_device`. It integrates with user space through `/dev/sg*`, ioctl commands, poll/fasync, mmap of the reserved buffer, sysfs `scsi_generic` devices, and optional `/proc/scsi/sg/*` diagnostics. Block tracing ioctls are forwarded to the underlying request queue. Unknown or selected SCSI ioctls are delegated to `scsi_ioctl` after error-recovery checks.

Request submission integrates with blk-mq by allocating a request against the SCSI device request queue, filling the SCSI command payload, mapping user buffers or preallocated pages, assigning `sg_rq_end_io`, and executing the request asynchronously.

## Risks

The legacy read/write API is explicitly security-sensitive. `sg_check_file_access` rejects calls after credential changes because inherited sg descriptors can otherwise allow unsafe elevated-context I/O. Any change to read/write paths must preserve this check and command-permission enforcement for read-only fds.

Lifetime and concurrency are high risk. The code uses separate locks for the global minor IDR, per-device fd list, per-fd request list, and per-fd mutable settings, plus krefs spanning async completion and delayed cleanup. Races around `detaching`, orphan requests, request removal, and fd destruction can become use-after-free or missed-wakeup bugs.

Buffer mapping is another risk area. Direct I/O, mmap I/O, reserved buffers, indirect pages, compat headers, `SG_DXFER_TO_FROM_DEV`, and user-copy error paths all have different cleanup requirements. `sg_finish_rem_req` must run in user context when unmapping user pages, and reserved-buffer ownership must be released exactly once.

The ioctl surface has legacy compatibility behavior, including odd timeout return conventions and intentionally successful no-op `SG_SET_FORCE_LOW_DMA`. Tightening behavior can break existing applications.

## Test/build signals

Build coverage should include this file with `CONFIG_CHR_DEV_SG` and, for diagnostic paths, `CONFIG_SCSI_PROC_FS`; compat builds exercise `compat_sg_io_hdr` and `put_compat_request_table`. Useful runtime signals are successful creation/removal of `/dev/sg*` and `/sys/class/scsi_generic/sg*`, clean module init/exit, correct `SG_GET_VERSION_NUM`, `SG_IO` success/failure propagation, poll/read readiness for asynchronous writes, mmap reserve-buffer faults, direct-I/O fallback behavior when `allow_dio` is disabled, and detach behavior returning `-ENODEV` while waking blocked readers/openers.

