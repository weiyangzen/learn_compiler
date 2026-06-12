# Research: sources/linux/drivers/message/fusion/mptscsih.c

## Purpose

This file is the shared Fusion MPT SCSI initiator implementation used by protocol-specific host drivers such as SAS, SPI, and FC. It builds MPI SCSI I/O request frames from Linux `scsi_cmnd` objects, maps scatter-gather lists and chain buffers, completes SCSI commands, issues task-management and internal commands, handles SCSI error recovery, manages per-device hostdata, supports integrated RAID helper lookups, processes IOC reset/event notifications, and exposes common host sysfs attributes.

## Important APIs/Data Structures

- Exported SCSI entry points include `mptscsih_qcmd()`, `mptscsih_io_done()`, `mptscsih_abort()`, `mptscsih_dev_reset()`, `mptscsih_bus_reset()`, `mptscsih_host_reset()`, `mptscsih_sdev_configure()`, `mptscsih_sdev_destroy()`, `mptscsih_change_queue_depth()`, and `mptscsih_bios_param()`.
- Exported lifecycle and adapter callbacks include `mptscsih_remove()`, `mptscsih_shutdown()`, optional `mptscsih_suspend()`/`mptscsih_resume()`, `mptscsih_ioc_reset()`, and `mptscsih_event_process()`.
- Exported helper APIs include `mptscsih_IssueTaskMgmt()`, `mptscsih_taskmgmt_complete()`, `mptscsih_taskmgmt_response_code()`, `mptscsih_scandv_complete()`, `mptscsih_flush_running_cmds()`, `mptscsih_is_phys_disk()`, `mptscsih_raid_id_to_num()`, and `mptscsih_get_scsi_lookup()`.
- Adapter-owned arrays and queues drive request tracking: `ioc->ScsiLookup`, `ioc->ReqToChain`, `ioc->ChainToChain`, `ioc->FreeChainQ`, `ioc->RequestNB`, sense buffers, and `host_scribble` on each `scsi_cmnd`.
- Per-target/per-device state is carried in `VirtTarget` and `VirtDevice` pointers attached to `scsi_target->hostdata` and `scsi_device->hostdata`.
- Management state uses `ioc->taskmgmt_cmds`, `ioc->internal_cmds`, status flags such as `MPT_MGMT_STATUS_COMMAND_GOOD`, completions, and mutexes.

## Control Flow

- `mptscsih_qcmd()` is the common queuecommand path. It checks task-management quiesce state, gets a request frame, encodes target/bus/LUN/CDB/control/data length, maps SCSI data through `mptscsih_AddSGE()`, installs the command in `ioc->ScsiLookup`, and posts the frame with `mpt_put_msg_frame()`.
- `mptscsih_AddSGE()` maps the SCSI scatterlist and fills MPI SGEs. If the request frame cannot hold all entries, it allocates chain buffers from `ioc->FreeChainQ`, links them through chain elements, and records the chain mapping for later cleanup.
- `mptscsih_io_done()` is the main completion callback. It validates request indexes, clears the lookup entry, handles deleted SAS targets, copies autosense data, translates MPI IOC/SCSI status into Linux SCSI results, updates residuals, handles queue-full and transport-loss cases, frees chain buffers, unmaps DMA, and calls `scsi_done()`.
- Error recovery paths issue MPI SCSI task-management frames through `mptscsih_IssueTaskMgmt()`. Abort, device reset, bus reset, and host reset wrappers choose task type, find the command context to abort, wait for completion, and escalate to IOC reset when needed.
- Internal command flow in `mptscsih_do_cmd()` issues driver-generated commands such as INQUIRY, TUR, REQUEST SENSE, READ/WRITE BUFFER, RESERVE/RELEASE, START STOP, and SYNCHRONIZE CACHE for scanning, validation, and shutdown cleanup.
- Device teardown calls `mptscsih_search_running_cmds()`, optionally sends SYNCHRONIZE CACHE, releases `VirtDevice`, and clears `sdev->hostdata`.
- IOC reset processing quiesces or flushes outstanding commands by reset phase, marks management commands as reset, and wakes completions so blocked management paths can unwind.

## Dependencies

- Linux kernel SCSI facilities: `scsi_cmnd`, `scsi_device`, `Scsi_Host`, tagged command queueing, scatter-gather DMA mapping, error handling result codes, queue-depth helpers, and sysfs attribute groups.
- Fusion MPT base from `mptbase.h`: adapter state, frame allocation/free/posting, high-priority task management, hard/soft reset helpers, event logging, chain buffers, sense buffers, RAID page helpers, and debug/log macros.
- Public declarations and constants from `mptscsih.h`, including scan/domain-validation flags, internal command flags, queue-depth defaults, and exported function prototypes.
- MPI status, SCSI I/O, task-management, RAID, and SAS log-info structures/constants through Fusion MPT headers and `lsi/mpi_log_sas.h`.

## Integration Points

- Protocol drivers call these exported functions from their `scsi_host_template` implementations. In the listed set, `mptsas.c` delegates queuecommand, error handlers, device destroy/configure, queue depth, host attributes, BIOS geometry, and reset handling here.
- Fusion MPT base invokes `mptscsih_io_done()`, `mptscsih_taskmgmt_complete()`, and `mptscsih_scandv_complete()` through registered context IDs.
- Integrated RAID support is shared with SAS code through `mptscsih_is_phys_disk()` and `mptscsih_raid_id_to_num()`, which inspect IOC RAID pages and inactive-component lists.
- Sysfs host attributes expose firmware, BIOS, MPI, product, NVDATA, board, delay, and debug-level values through `mptscsih_host_attr_groups`.
- Reboot, suspend, remove, and shutdown paths use SYNCHRONIZE CACHE and command flushing to keep disks consistent before adapter teardown.

## Risks

- Request tracking relies on matching request-frame indexes, `host_scribble`, and `ioc->ScsiLookup`. Any missed clear or stale frame pointer can corrupt completions or leak frames.
- Scatter-gather chain-buffer handling is intricate. Failure paths must free chain buffers and unmap DMA consistently, especially when chain allocation fails after partial setup.
- Completion status translation is broad and protocol-sensitive. SAS nexus loss, FC logout/no-link behavior, underruns, autosense failures, and residual mismatches all map to different Linux SCSI results.
- Task-management commands serialize through adapter flags and mutexes, but timeouts can trigger hard or soft resets. Changes here can deadlock error handling or reset a controller unnecessarily.
- Internal commands are documented as single-threaded and use shared adapter management state, so new users must avoid concurrent access assumptions.
- RAID physical disk lookup scans active, dual-path, and inactive RAID metadata; stale firmware pages can make hidden-disk classification wrong.

## Test/Build Signals

- Build signal: this file exports many symbols consumed by protocol modules, so successful module linking requires the exported names and prototypes in `mptscsih.h` to match.
- I/O signal: normal reads/writes should produce successful `mptscsih_qcmd()` frame posts and `mptscsih_io_done()` completions with correct residual and sense handling.
- Error-handling signal: abort, device reset, bus reset, and host reset should complete or escalate predictably, with management completions waking waiters and flushing affected commands.
- RAID signal: hidden physical disks and RAID volume mappings should be classified correctly by `mptscsih_is_phys_disk()` and `mptscsih_raid_id_to_num()`.
- Sysfs signal: host attributes such as `version_fw`, `version_bios`, `version_mpi`, `version_product`, `io_delay`, `device_delay`, and writable `debug_level` should appear on registered SCSI hosts.
