# Research: sources/linux/drivers/nvme/host/core.c

## Purpose

`core.c` is the central NVMe host framework implementation. It owns common controller lifecycle management, request setup/completion, namespace discovery and block device registration, controller identify/configuration, async event handling, queue/tagset allocation helpers, freeze/quiesce helpers, and module-level setup for NVMe character devices, sysfs classes, and workqueues. Transport drivers call into this file through exported helpers while supplying transport-specific `struct nvme_ctrl_ops` callbacks for register access, request submission, reset/delete behavior, and optional limits.

## Important APIs and Data Structures

The file relies on common NVMe structures declared in `nvme.h`, especially `struct nvme_ctrl`, `struct nvme_ns`, `struct nvme_ns_head`, `struct nvme_subsystem`, `struct nvme_request`, and `struct nvme_ctrl_ops`. Its local `struct nvme_ns_info` is the scan-time namespace descriptor that carries namespace IDs, CSI, ANA group, end group, readiness, read-only, rotational, metadata, and FDP placement information before it is committed into `nvme_ns` and `nvme_ns_head`.

Exported lifecycle APIs include `nvme_init_ctrl()`, `nvme_add_ctrl()`, `nvme_init_ctrl_finish()`, `nvme_start_ctrl()`, `nvme_stop_ctrl()`, `nvme_uninit_ctrl()`, `nvme_reset_ctrl()`, `nvme_reset_ctrl_sync()`, `nvme_delete_ctrl()`, `nvme_delete_ctrl_sync()`, and `nvme_change_ctrl_state()`. Exported request helpers include `nvme_init_request()`, `nvme_setup_cmd()`, `nvme_cleanup_cmd()`, `nvme_complete_rq()`, `nvme_complete_batch_req()`, `nvme_submit_sync_cmd()`, `__nvme_submit_sync_cmd()`, `nvme_execute_rq()`, `nvme_host_path_error()`, and cancellation helpers for I/O and admin tagsets.

Queue and namespace APIs include `nvme_alloc_admin_tag_set()`, `nvme_remove_admin_tag_set()`, `nvme_alloc_io_tag_set()`, `nvme_remove_io_tag_set()`, `nvme_remove_namespaces()`, `nvme_find_get_ns()`, `nvme_mark_namespaces_dead()`, `nvme_start_freeze()`, `nvme_wait_freeze()`, `nvme_unfreeze()`, `nvme_quiesce_io_queues()`, `nvme_unquiesce_io_queues()`, `nvme_quiesce_admin_queue()`, `nvme_unquiesce_admin_queue()`, `nvme_sync_io_queues()`, and `nvme_sync_queues()`. User-visible file operations are provided for controller devices and namespace character devices, while block device operations are exposed through `nvme_bdev_ops`.

Global state includes the shared workqueues `nvme_wq`, `nvme_reset_wq`, and `nvme_delete_wq`; subsystem and namespace minor ID allocators; NVMe controller, subsystem, and generic namespace classes; and module parameters for admin/I/O timeouts, shutdown timeout, retry count, APST behavior, and protection-information offset handling.

## Control Flow

Controller setup starts with `nvme_init_ctrl()`, which initializes locking, SRCU, lists, work items, keep-alive/failfast work, discard fallback storage, authentication, multipath state, and the controller device object. `nvme_add_ctrl()` names and registers the controller cdev/device, exposes latency tolerance handling, initializes controller-level fault injection, and takes a controller reference. Once a transport has admin connectivity, `nvme_init_ctrl_finish()` reads version/register data, clamps queue size, identifies the controller, initializes or reuses a subsystem, loads command effects, configures APST, timestamps, host behavior, OPAL, hwmon, keep-alive, and marks identify data as cached.

State transitions are centralized in `nvme_change_ctrl_state()`, which permits only selected transitions among `NEW`, `CONNECTING`, `LIVE`, `RESETTING`, `DELETING`, `DELETING_NOIO`, and `DEAD`. The transition side effects kick requeue lists and manage fabrics failfast timers. Reset and delete paths schedule work on dedicated reset/delete workqueues; deletion flushes reset work, stops the controller, removes namespaces, delegates transport deletion, and uninitializes core state.

Request submission flows through `nvme_setup_cmd()` for block requests or `nvme_init_request()` for passthrough/admin requests. Setup translates block operations into NVMe commands: flush, read, write, zone operations, write zeroes, discard/DSM, and zone append. Completion enters `nvme_complete_rq()` or `nvme_complete_batch_req()`, cleans special payloads, updates keep-alive traffic observations, chooses `COMPLETE`, `RETRY`, `FAILOVER`, or `AUTHENTICATE`, then ends, requeues, fails over, or starts DH-HMAC-CHAP authentication. Status mapping is done by `nvme_error_status()`, with retries bounded by module parameter and command retry delay information.

Namespace discovery is driven by `nvme_queue_scan()` and `nvme_scan_work()`. A scan refreshes non-MDTS limits, clears changed namespace logs when needed, then uses Identify Active Namespace List when available or a sequential fallback. Each NSID is fed to `nvme_scan_ns()`, which gathers namespace descriptors, command set independent data or legacy identify data, removes detached namespaces, updates existing namespaces, or allocates new ones. Allocation creates a disk through blk-mq, initializes or joins a namespace head, configures queue limits and integrity, registers the disk and optional namespace cdev, attaches multipath state, and initializes namespace fault injection. Removal unwinds the reverse path with SRCU synchronization, multipath cleanup, cdev/disk deletion, list removal, and final references.

Async events complete through `nvme_complete_async_event()`. Notices can queue namespace scans, start firmware activation handling, schedule ANA work, or emit userspace uevents. Firmware activation quiesces queues, waits for processing pause to clear, transitions back to live, updates firmware slot information, and requeues async events.

Module initialization validates NVMe command structure sizes, allocates the three workqueues, registers controller and namespace character device regions, registers NVMe classes, and initializes authentication. Module exit tears those resources down in reverse order and destroys ID allocators.

## Dependencies

This file depends heavily on Linux block and blk-mq APIs, device/cdev/class registration, workqueues, SRCU/RCU, mutexes/spinlocks, IDA, xarrays, debug/trace helpers, PM QoS, optional block integrity, optional OPAL, optional zoned block support, optional multipath, optional host authentication, and NVMe protocol definitions. It includes `nvme.h`, `fabrics.h`, `trace.h`, and `<linux/nvme-auth.h>`.

Transport-specific behavior enters through `ctrl->ops`, including register reads/writes, async event submission, stop/delete/free callbacks, virtual boundary reporting, PCI P2PDMA support, and transport flags such as `NVME_F_FABRICS`, `NVME_F_BLOCKING`, and `NVME_F_METADATA_SUPPORTED`. Fabrics-specific logic uses `ctrl->opts`, `nvmf_ctrl_subsysnqn()`, connect queue reservations, fabrics queue allocation, keep-alive requirements, and metadata restrictions.

## Integration Points

Transport drivers integrate by allocating `struct nvme_ctrl`, calling `nvme_init_ctrl()`, creating admin and I/O tagsets through the exported helpers, finishing identification with `nvme_init_ctrl_finish()`, adding the controller with `nvme_add_ctrl()`, and using `nvme_start_ctrl()` after queues are live. They call `nvme_stop_ctrl()`, `nvme_remove_namespaces()`, `nvme_remove_*_tag_set()`, and `nvme_uninit_ctrl()` during reset/removal. Queue operations call `nvme_setup_cmd()`, `nvme_complete_rq()`, and timeout/cancel helpers.

Userspace integrates through `/dev/nvmeX` controller cdevs, namespace block devices, namespace generic cdevs, sysfs class devices, uevents for controller connection/discovery/AEN changes, module parameters, PM QoS latency controls, and debugfs fault injection initialized from this file. Multipath, authentication, hwmon, ioctl, passthrough, persistent reservations, and zoned namespace support are separate host modules used through function calls and exported symbols.

## Risks

State transition correctness is high risk because reset, delete, connect, async event, failfast, and namespace scan paths run asynchronously on multiple workqueues. Incorrect locking or missing flushes can race queue teardown, async event resubmission, or namespace list mutation. Namespace identity handling is data-integrity sensitive: duplicate NGUID/EUI64/UUID handling determines whether a device is rejected, warned, or cleared, and errors here can corrupt multipath or persistent userspace naming.

Request completion risk centers on retry/failover decisions, DNR handling, command cleanup, special discard payload ownership, and authentication-required retry behavior. Queue limit updates are complex because identify data, metadata, integrity, atomic writes, discard limits, FDP streams, zoned constraints, and multipath stacked limits all interact while queues are frozen. Fabrics controllers have extra risks around mandatory keep-alive support, connect queues, failfast timers, and metadata restrictions.

Module and device lifetime risks include reference mismatches between controller devices, subsystems, namespace heads, disks, cdevs, SRCU readers, and transport modules. The code contains many unwind paths, so changes should preserve reverse-order cleanup and avoid freeing queue resources while work items can still submit commands.

## Test and Build Signals

Build-time signals include the `BUILD_BUG_ON()` checks in `_nvme_check_size()` for 64-byte command structures and identify/log sizes, plus conditional compilation paths for `CONFIG_BLK_DEV_ZONED`, `CONFIG_BLK_SED_OPAL`, `CONFIG_NVME_MULTIPATH`, and `CONFIG_NVME_HOST_AUTH`. Module initialization failure paths exercise workqueue, class, chrdev, and auth registration unwind.

Runtime signals include kernel logs for identify failures, namespace scan failures, duplicate IDs, APST configuration, keep-alive failures, connect/disconnect uevents, async event handling, firmware activation timeouts, and queue mapping/limit changes. Practical validation should cover controller probe/reset/remove, admin and I/O passthrough, block read/write/flush/discard/write-zeroes, namespace add/remove/rescan, multipath namespaces, fabrics controllers, keep-alive timeout behavior, authentication-required completions, AEN-driven rescans, and debugfs fault injection.
