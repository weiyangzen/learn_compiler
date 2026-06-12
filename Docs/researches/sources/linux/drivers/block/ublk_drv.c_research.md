# Research: sources/linux/drivers/block/ublk_drv.c

## Purpose
`ublk_drv.c` implements the Linux userspace block driver. It exposes a control plane through the `ublk-control` misc device, creates per-device character devices for userspace daemons, registers block disks backed by `blk-mq`, and bridges request execution to userspace through `io_uring` commands. The file covers device lifecycle, parameter validation, request dispatch, completion, cancellation, recovery, zoned support, integrity support, and shared-memory zero-copy buffer registration.

## Important APIs and data structures
- `struct ublk_device` is the per-device state holder. This file populates its queue topology, block limits, parameters, shared-memory buffer tree, `gendisk`, `blk_mq_tag_set`, and recovery/cancellation state.
- `struct ublk_queue` is the per-hardware-queue runtime object. It owns `struct ublk_io` arrays, per-queue command buffers, batch-fetch state, event FIFOs, and cancellation flags.
- `struct ublk_io` is the per-tag I/O slot. It tracks mapped buffer state, ownership transitions between kernel and userspace, request references, auto buffer registration state, and the active `io_uring_cmd` or in-flight request.
- `struct ublksrv_io_desc` is the shared request descriptor written by the kernel and consumed by the userspace daemon. `ublk_setup_iod()` translates block-layer operations into this format.
- `ublk_ctrl_uring_cmd()` is the control entrypoint for `UBLK_U_CMD_*` operations such as add/delete device, start/stop device, set/get params, quiesce, recovery, and shared-memory buffer registration.
- `ublk_ch_uring_cmd()` and `ublk_ch_batch_io_uring_cmd()` are the data-plane entrypoints on per-device char devices for fetch/commit style request exchange with userspace.
- `ublk_mq_ops` and `ublk_batch_mq_ops` connect the driver to `blk-mq`; queueing flows through `ublk_queue_rq()`, `ublk_queue_rqs()`, `ublk_batch_queue_rq()`, `ublk_batch_queue_rqs()`, and `ublk_commit_rqs()`.
- The maple-tree buffer registry (`ub->buf_tree`) plus `ublk_ctrl_reg_buf()`, `ublk_ctrl_unreg_buf()`, and `ublk_try_buf_match()` implement shared-memory zero-copy matching by pinned PFN ranges.

## Control flow
- Initialization starts at `ublk_init()`: it checks build assumptions, allocates char-device infrastructure, initializes global ID tracking, and registers the control misc device.
- Userspace first sends `UBLK_CMD_ADD_DEV` through `ublk_ctrl_uring_cmd()`. `ublk_ctrl_add_dev()` validates feature flags, allocates `struct ublk_device`, allocates a device number, creates the `blk_mq_tag_set`, and initializes queues and the per-device char device.
- Userspace then sends `UBLK_CMD_SET_PARAMS`; `ublk_ctrl_set_params()` copies the parameter block from userspace and runs `ublk_validate_params()` for block sizes, discard settings, zoned settings, DMA alignment, segment limits, and integrity fields.
- `UBLK_CMD_START_DEV` calls `ublk_ctrl_start_dev()`, which builds `queue_limits`, allocates a `gendisk`, applies validated params, marks the device live, optionally revalidates zones, and calls `add_disk()`. Partition scanning is deferred to async work to avoid deadlocks around userspace-served I/O.
- Normal request submission enters via `ublk_queue_rq()` or the batched variants. `ublk_prep_req()` rejects fail/recovery/cancel states, fills the request descriptor with `ublk_setup_iod()`, and starts the request. Queueing then schedules task-work callbacks so the owning userspace daemon thread is notified through `io_uring_cmd_complete_in_task()`.
- `ublk_dispatch_req()` runs in task-work context. Depending on feature flags, it may request a userspace-provided data address (`UBLK_IO_RES_NEED_GET_DATA`), map/copy data into kernel-owned buffers, attempt shared-memory zero-copy matching, perform auto buffer registration, initialize request references, and finally complete the `io_uring` command to userspace with `UBLK_IO_RES_OK`.
- Completion returns through the char-device `io_uring` command path. `ublk_ch_uring_cmd_local()`/batch helpers validate userspace commit/fetch data, finish data transfers, and call `__ublk_complete_rq()` to unmap buffers, update partial progress, and end or requeue the request.
- Recovery and teardown are explicit. `ublk_ctrl_quiesce_dev()` quiesces queues and waits for idle commands; `ublk_ctrl_start_recovery()` and `ublk_ctrl_end_recovery()` transition between quiesced/fail states and a resumed daemon; `ublk_remove()`/`ublk_stop_dev()`/`ublk_ctrl_del_dev()` tear down disks, queues, char devices, and IDs.

## Dependencies
- Block-layer dependencies are extensive: `blk-mq`, `gendisk`, queue limits, zoned block APIs, integrity metadata, and request mapping helpers.
- The userspace transport depends on `io_uring` command support, including task-work completions, buffer selection, and buffer registration helpers.
- Memory-management dependencies include page pinning (`pin_user_pages_fast`), maple trees for PFN-range lookup, `xarray` for zoned report descriptors, and `kfifo` for batch event queues.
- Permission and device lookup paths depend on VFS helpers such as `kern_path()`, `inode_permission()`, and device-stat queries.
- Feature surfaces are gated by config options including `CONFIG_BLK_DEV_ZONED` and `CONFIG_BLK_DEV_INTEGRITY`.

## Integration points
- The control-plane API is defined by `uapi/linux/ublk_cmd.h`; this file implements both control commands and per-I/O commands expected by the userspace `ublksrv` daemon.
- The block layer sees standard disks named `ublkb<N>` with queue limits derived from userspace parameters.
- The userspace daemon interacts through two device types created here: the global `ublk-control` misc device and per-device character devices with `uring_cmd`, `read_iter`, `write_iter`, and optional batch I/O file operations.
- Shared-memory zero-copy integrates userspace-registered buffers with kernel requests via `ublk_try_buf_match()`, allowing request pages to be matched against pinned PFN runs.
- Recovery and unprivileged-device behavior are enforced here, including ownership checks, PID validation, char-device path permission checks, and feature suppression for unprivileged devices.

## Risks
- The file is concurrency-heavy: ownership of `struct ublk_io` flips between kernel and daemon, and correctness relies on flag transitions, queue freezing, task-work execution, and refcount invariants. Bugs here can produce UAFs or stuck I/O.
- Forward progress is fragile in low-memory cases. `ublk_start_io()` can requeue requests when mapping fails, and comments note that a true forward-progress reservation is still a TODO.
- Recovery/quiesce logic is subtle. The driver mixes live, quiesced, fail-I/O, and stopping states; incorrect sequencing can deadlock teardown or lose in-flight requests.
- Shared-memory buffer registration pins user pages long-term and stores PFN ranges in a maple tree. Registration leaks, incorrect unpinning, or stale range matching would have memory and correctness impact.
- Zoned and integrity support add extra validation and field reuse. Mismatched feature negotiation between kernel and userspace could corrupt command interpretation.

## Test/build signals
- The file is the implementation body of the `ublk` kernel module and ends with `module_init(ublk_init)`, `module_exit(ublk_exit)`, `MODULE_DESCRIPTION("Userspace block device")`, and `MODULE_LICENSE("GPL")`.
- Presence of separate `blk_mq_ops` tables for normal and batched modes is a strong build/runtime signal that both dispatch styles are supported and compiled from this file.
- Validation paths cover most externally visible parameter contracts: bad block sizes, discard geometry, zoned metadata, integrity metadata, and shared-memory buffer registration arguments are rejected early.
- Runtime diagnostics are present through `pr_warn`, `pr_warn_ratelimited`, and `pr_devel`, especially around invalid feature combinations, batch failures, and permission or lifecycle errors.
