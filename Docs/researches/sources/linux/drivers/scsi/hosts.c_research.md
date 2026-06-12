# Research: sources/linux/drivers/scsi/hosts.c

## Purpose

This file implements core SCSI host allocation, registration, state management, lookup, reference handling, workqueue helpers, and busy-command iteration for the Linux SCSI mid-layer. It is the mid-to-low-level interface used by host bus adapter drivers to create a `Scsi_Host`, publish it to the device model, expose it through the `scsi_host` class, and eventually remove and release it.

The file also registers the `scsi_host` class and owns global host numbering through an ID allocator. It exports the key lifecycle APIs that low-level drivers call around their own hardware-specific initialization and teardown.

## Important APIs and Data Structures

- `scsi_host_set_state(struct Scsi_Host *shost, enum scsi_host_state state)` enforces legal transitions among `SHOST_CREATED`, `SHOST_RUNNING`, `SHOST_RECOVERY`, `SHOST_CANCEL`, `SHOST_CANCEL_RECOVERY`, `SHOST_DEL`, and `SHOST_DEL_RECOVERY`.
- `scsi_host_alloc(const struct scsi_host_template *sht, int privsize)` allocates and initializes a `Scsi_Host` plus optional private driver storage.
- `scsi_add_host_with_dma(struct Scsi_Host *shost, struct device *dev, struct device *dma_dev)` publishes an allocated host, initializes sense cache and blk-mq tags, enables runtime PM, registers device-model objects, allocates transport data/workqueues, creates sysfs/proc entries, and creates a pseudo device for reserved commands when needed.
- `scsi_remove_host(struct Scsi_Host *shost)` transitions the host toward cancellation/deletion, blocks new device attachment by state, drains TMF work, forgets devices, drops tag-set references, unregisters transport/class devices, and removes the generic device.
- `scsi_host_lookup()`, `scsi_host_get()`, and `scsi_host_put()` implement lookup and lifetime management.
- `scsi_host_busy()`, `scsi_host_complete_all_commands()`, and `scsi_host_busy_iter()` iterate blk-mq busy tags to count, complete, or visit in-flight SCSI commands.
- `scsi_queue_work()` and `scsi_flush_work()` operate on the optional per-host transport workqueue.
- `scsi_init_hosts()` and `scsi_exit_hosts()` register/unregister the `scsi_host` class and destroy the host index IDA.

Important state/data objects include:

- `struct Scsi_Host`, whose fields initialized here include locks, state, device lists, EH lists, wait queues, scan mutex, host number, template-derived limits, runtime PM device objects, error-handler thread, TMF workqueue, optional transport workqueue, blk-mq tag set reference, and transport data.
- `struct scsi_host_template`, which supplies defaults such as queue depth, SG limits, command length policy, blocking policy, host groups, error handlers, and optional reserved-command support.
- `shost_class`, a `struct class` named `scsi_host`, with `scsi_shost_groups` and a class release callback that drops the generic host device reference.
- `scsi_host_type`, a `struct device_type` whose release function performs final host cleanup.
- `host_index_ida`, the global allocator for `host_no`.

## Control Flow

Allocation begins with `scsi_host_alloc()`. It zero-allocates `sizeof(struct Scsi_Host) + privsize`, initializes locks/lists/wait queues/mutexes, sets the initial state to `SHOST_CREATED`, allocates a global host number, applies default limits, copies selected fields from the host template, calculates the EH deadline from the module parameter, initializes generic and class device objects, starts the SCSI error-handler thread, creates a TMF workqueue, and creates the proc host directory. Failure before publication releases the generic device, which drives `scsi_host_dev_release()`.

Registration continues in `scsi_add_host_with_dma()`. It rejects hosts without `can_queue` and hosts that request reserved commands without `queue_reserved_command`. It clamps `cmd_per_lun`, initializes the sense cache, sets the device parent and DMA device, limits `max_sectors` by DMA mapping size, sets up blk-mq tags, initializes the tag-set reference and completion, enables runtime PM and async suspend, adds the generic SCSI bus device, changes state to `SHOST_RUNNING`, takes a parent reference, adds the `scsi_host` class device, allocates transport-private host data and optional host workqueue, registers sysfs, creates a pseudo SCSI device when reserved commands are enabled, adds proc entries, and drops the temporary runtime-PM usage reference.

Removal starts in `scsi_remove_host()`. Under the scan mutex and host lock it attempts `SHOST_CANCEL`, falling back to `SHOST_CANCEL_RECOVERY` for recovery-in-progress cases. It then gets a runtime-PM reference, flushes TMF work, forgets devices, removes proc entries, drops the tag-set reference and waits for `tagset_freed`, transitions to `SHOST_DEL` or `SHOST_DEL_RECOVERY`, unregisters the transport and class devices, and deletes the generic device.

Final release is centralized in `scsi_host_dev_release()`. It waits for pending RCU callbacks, destroys TMF/error-handler/transport workqueue resources, removes proc/name resources for never-added hosts, frees transport host data, frees the host number, drops the parent device reference for published hosts, and frees the host allocation.

Lookup and reference handling flow through `scsi_host_lookup()`, which uses `class_find_device()` with `__scsi_host_match()` and then calls `scsi_host_get()`. `scsi_host_get()` refuses hosts already in `SHOST_DEL`; otherwise it increments the generic device reference. `scsi_host_put()` drops that reference.

Busy-command helpers all iterate the host tag set. `scsi_host_busy()` counts commands with `SCMD_STATE_INFLIGHT`. `scsi_host_complete_all_commands()` unmaps DMA, sets a host status, and calls `scsi_done()` for every busy request; the caller is explicitly responsible for stopping concurrent submission/completion. `scsi_host_busy_iter()` adapts blk-mq request iteration into a callback over `struct scsi_cmnd`.

## Dependencies

This file depends on the Linux device model, class registration, runtime PM, workqueues, kthreads, completions, IDA allocation, blk-mq tag iteration, transport classes, platform bus fallback, and SCSI internal helpers. Included SCSI headers provide `struct Scsi_Host`, `struct scsi_host_template`, `struct scsi_cmnd`, SCSI device definitions, and transport hooks.

Important local dependencies include `scsi_priv.h` and `scsi_logging.h`. The implementation calls many mid-layer helpers defined outside this file, including `scsi_init_sense_cache()`, `scsi_mq_setup_tags()`, `scsi_mq_free_tags()`, `scsi_sysfs_add_host()`, `scsi_proc_host_add()`, `scsi_proc_host_rm()`, `scsi_proc_hostdir_add()`, `scsi_proc_hostdir_rm()`, `scsi_error_handler()`, `scsi_forget_host()`, `scsi_autopm_get_host()`, `scsi_autopm_put_host()`, `scsi_dma_unmap()`, and `scsi_done()`.

## Integration Points

- Low-level SCSI drivers call `scsi_host_alloc()` to obtain a host object with private storage and `scsi_add_host()`/`scsi_add_host_with_dma()` to publish it. Later they call `scsi_remove_host()` and `scsi_host_put()`.
- The Linux device model sees two devices per published host: `shost_gendev` on `scsi_bus_type` and `shost_dev` in the `scsi_host` class. Class release drops the generic device reference, while generic device release frees host resources.
- The SCSI transport layer integrates through `shost->transportt`, optional `transportt->host_size`, optional `transportt->create_work_queue`, `transport_unregister_device()`, and per-host workqueue helpers.
- blk-mq integrates through `scsi_mq_setup_tags()`, tag-set lifetime reference counting, busy tag iteration, and freeing via `scsi_mq_free_tags()`.
- Runtime PM is enabled during host registration and used during removal to keep the host active while teardown drains work and forgets devices.
- Procfs and sysfs integration is created or removed through SCSI proc/sysfs helper calls and `sht->shost_groups`.

## Risks

- Host state transitions are strict. Drivers or recovery paths that call lifecycle APIs out of order can hit `-EINVAL`, skipped teardown, or logged illegal transitions.
- Registration has multiple partially initialized states. Error labels rely on device reference counting and release callbacks to free the right resources, so changes to ordering around `device_add()`, `put_device()`, runtime PM, or tag-set refs are high risk.
- `scsi_remove_host()` waits for the tag-set reference count to drop because command-private cleanup can need the host pointer. Leaking a reference can hang removal.
- `scsi_host_complete_all_commands()` has no internal protection against concurrent submission or completion; misuse can double-complete or race command ownership.
- Optional workqueues are conditional on transport settings. Calling `scsi_queue_work()` or `scsi_flush_work()` without a created workqueue logs an error and returns/falls through without doing useful work.
- The EH deadline module parameter is converted to jiffies and clamped to `INT_MAX`; incorrect values can materially affect error recovery timing.

## Test/Build Signals

- Build signals include successful compilation with the current `struct Scsi_Host`, `struct scsi_host_template`, transport template, blk-mq, PM, and device model APIs.
- Host allocation tests should verify initialized defaults, unique `host_no` assignment, EH thread creation, TMF workqueue creation, and cleanup when allocation fails after partial initialization.
- Registration tests or runtime traces should show `scsi_add_host_with_dma()` rejecting invalid templates, setting runtime PM active, adding both device objects, initializing tag sets, and publishing sysfs/proc entries.
- Removal tests should show legal state transitions through cancel/delete paths, drained TMF work, forgotten devices, freed tags after `tagset_refcnt` reaches zero, unregistered transport/class devices, and eventual `scsi_host_dev_release()`.
- Busy-command helper validation should cover in-flight counting, callback iteration, and all-command completion only under externally quiesced submission/completion conditions.
- Class lifecycle validation should cover `scsi_init_hosts()` registering `scsi_host`, `scsi_exit_hosts()` unregistering it, and lookup/get/put behavior for existing, deleted, and nonexistent host numbers.
