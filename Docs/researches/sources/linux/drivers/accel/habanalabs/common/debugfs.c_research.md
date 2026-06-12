# Research: sources/linux/drivers/accel/habanalabs/common/debugfs.c

## Purpose
This file implements the Habanalabs common debugfs surface. It exposes live driver state, low-level device controls, memory/register inspection hooks, MMU and VM dumps, command-submission inventories, DIO statistics, state-dump buffers, and optional secured controls such as I2C and LED access.

## Important APIs/data structures
- `struct hl_dbg_device_entry`: central debugfs state container attached to `hdev`. It holds per-device file entries, root dentry, blobs, state-dump buffers, lists for tracked runtime objects, and the locks protecting those lists.
- `struct hl_debugfs_entry`: per-node wrapper used by generic show/write dispatch.
- `hl_debugfs_list[]`: table-driven mapping from debugfs filenames to show/write callbacks for higher-level informational nodes such as `command_submission`, `vm`, `mmu`, and DIO views.
- Show functions such as `command_buffers_show()`, `command_submission_show()`, `command_submission_jobs_show()`, `userptr_show()`, `vm_show()`, `mmu_show()`, `engines_show()`, and DIO printers render current tracked state into `seq_file`.
- `hl_debugfs_open()` and `hl_debugfs_write()`: generic VFS glue that dispatches to the table-driven show/write handlers.
- `hl_debugfs_device_init()` / `hl_debugfs_device_fini()`: allocate and destroy the per-device debugfs bookkeeping structures.
- `hl_debugfs_add_device()`: populates the actual debugfs tree under the DRM accel debugfs root.
- Tracking hooks `hl_debugfs_add_file/cb/cs/job/userptr/ctx_mem_hash()` and matching remove helpers keep the live lists synchronized with runtime objects.
- `hl_debugfs_set_state_dump()`: rotates captured state-dump buffers under a write semaphore.

## Control flow
- The file defines many small debugfs operations, but the main structural flow begins with `hl_debugfs_device_init()`, which allocates the `entry_arr`, initializes blobs to empty, initializes all tracking lists, and sets up mutexes, spinlocks, and the state-dump semaphore.
- `hl_debugfs_add_device()` is called later when the DRM accel device already has a debugfs root. It stores that root and calls `add_files_to_device()` to create all generic nodes.
- `add_files_to_device()` creates scalar knobs and control files for memory scrubbing, register reads/writes, power state, device state, clock gating, monitor dumps, state dumps, timeout locking, watchdog timeout, and server type, then iterates `hl_debugfs_list[]` to create the table-driven informational files.
- If firmware security is disabled, `hl_debugfs_add_device()` also calls `add_secured_nodes()` to expose I2C parameter files, `i2c_data`, and LED write nodes. Those are intentionally omitted when firmware security is enabled.
- Generic table-driven files use `hl_debugfs_open()` plus `single_open()` to bind the `show` callback, and `hl_debugfs_write()` to forward writes only when a matching write function exists.
- Runtime object tracking is completely explicit. The rest of the driver calls `hl_debugfs_add_*()` when a file/context resource becomes live and the matching remove helper during teardown. Show functions then iterate those lists under the appropriate lock.
- The higher-level show functions are read-only projections over these tracked lists. For example, `command_submission_show()` walks `dev_entry->cs_list`, while `command_submission_jobs_show()` walks `cs_job_list`, and `vm_show()` walks contexts from `ctx_mem_hash_list` and then each context’s memory structures.
- `hl_debugfs_set_state_dump()` manages a ring of saved dumps. Each new dump advances `state_dump_head`, frees the old slot with `vfree`, stores the replacement pointer, and releases the write semaphore.
- Final teardown in `hl_debugfs_device_fini()` destroys mutexes, frees dynamic blobs and state-dump buffers, and frees the `entry_arr`.

## Dependencies
- Uses `hl_device_operational()` and `hdev->asic_funcs->send_cpu_message()` for secured I2C and LED operations.
- Reads runtime object state owned by command submission, memory management, and context code, including `hl_cb`, `hl_cs`, `hl_cs_job`, `hl_userptr`, `hl_ctx`, VM hash nodes, and MMU/engine data structures.
- Depends on the DRM accel device for `debugfs_root`, and on the Linux debugfs/seq_file APIs for file creation and output.
- Uses optional `hldio.h` functionality for DIO-related nodes when `CONFIG_HL_HLDIO` is enabled.

## Integration points
- Device lifecycle: `hl_device_init()` initializes the debugfs bookkeeping before kernel context creation, `hl_debugfs_add_device()` publishes nodes after the device is registered, and `hl_device_fini()` eventually calls `hl_debugfs_device_fini()`.
- Command submission and memory-management paths feed this file through add/remove hooks so the debugfs views remain live and current.
- Firmware/message path integration exists through I2C and LED control nodes, which package CPUCP packets and call `send_cpu_message()`.
- State-dump and monitor-dump interfaces are observability bridges for reset/debug tooling elsewhere in the driver.

## Risks
- The file exposes many mutable debugfs knobs with direct hardware implications, including register access, power-state changes, memory scrub, timeout behavior, I2C access, and LEDs. These are powerful but hazardous if enabled in the wrong environment.
- Correctness of the informational views depends on all producer sites consistently calling the corresponding add/remove hooks. Missing removal would leave stale pointers on debugfs lists; missing add would hide live objects.
- `vm_show()` and related dumpers walk large internal structures and combine device, context, and VM state under multiple locks. They are observability-oriented, not cheap; heavy use on large systems may perturb timing.
- Secured nodes are hidden only when `fw_security_enabled` is set. Any regression in that gating would widen the attack/debug surface on secured devices.

## Test/build signals
- Build-time feature gates are visible: DIO nodes exist only under `CONFIG_HL_HLDIO`, and some functionality is conditioned on device properties such as `supports_nvme` and `fw_security_enabled`.
- Runtime validation signals include explicit `-EBUSY`, `-EINVAL`, and logged failures for invalid I2C lengths, failed CPU messages, and debugfs write attempts to read-only table entries.
- The show functions provide immediate manual verification surfaces for CS lists, jobs, user pointers, VM mappings, MMU state, engine status, and accumulated state dumps, making this file a primary runtime inspection tool during driver testing.
