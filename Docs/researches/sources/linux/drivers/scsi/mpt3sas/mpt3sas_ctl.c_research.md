# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_ctl.c

## Purpose

`mpt3sas_ctl.c` implements the management/control plane for MPT Fusion SAS controllers. It exposes `/dev/mpt3ctl` and `/dev/mpt2ctl` misc devices, dispatches user-space ioctls, forwards selected MPI requests to firmware, reports asynchronous firmware events, manages diagnostic buffers, exports MCTP passthrough helpers for other kernel code, and publishes SCSI host/device sysfs attributes.

This file is not the core fast-path SCSI driver. It is the privileged side channel used by management utilities and diagnostics to query adapter state, post firmware commands, read trace buffers, tune logging, and trigger reset-related actions.

## Important APIs/Data Structures

- `mpt3sas_ctl_done()` is the completion callback used by commands sent with `ioc->ctl_cb_idx`. It validates the pending SMID, copies firmware replies into `ioc->ctl_cmds.reply`, copies SCSI sense or NVMe error response data into `ioc->ctl_cmds.sense`, clears `MPT3_CMD_PENDING`, and completes `ioc->ctl_cmds.done`.
- `mpt3sas_ctl_event_callback()` and `mpt3sas_ctl_add_to_event_log()` receive firmware events, filter them through `ioc->event_type[]`, write circular entries into `ioc->event_log`, and wake `poll()`/`fasync` waiters when an asynchronous event is available.
- `_ctl_ioctl_main()` is the common ioctl dispatcher for both mpt2 and mpt3 control devices. It reads `struct mpt3_ioctl_header`, validates the adapter with `_ctl_verify_adapter()`, serializes through `pci_access_mutex` and `ctl_cmds.mutex`, and dispatches opcodes such as `MPT3COMMAND`, `MPT3IOCINFO`, `MPT3EVENT*`, `MPT3HARDRESET`, `MPT3BTDHMAPPING`, and diagnostic-buffer commands.
- `_ctl_do_mpt_command()` is the generic firmware passthrough path for `MPT3COMMAND`. It copies the request frame from user space, allocates coherent DMA buffers for data-in/data-out, builds SG/PRP lists according to the MPI function, posts the SMID, waits for completion, and copies data, reply, and sense/error response information back to user space.
- Diagnostic buffer operations are implemented by `_ctl_diag_register_2()`, `_ctl_diag_register()`, `_ctl_diag_unregister()`, `_ctl_diag_query()`, `mpt3sas_send_diag_release()`, `_ctl_diag_release()`, `_ctl_diag_read_buffer()`, `_ctl_addnl_diag_query()`, and `_ctl_enable_diag_sbr_reload()`. They coordinate `ioc->diag_buffer[]`, `ioc->diag_buffer_dma[]`, `ioc->diag_buffer_sz[]`, `ioc->diag_buffer_status[]`, `ioc->unique_id[]`, diagnostic flags, and product-specific dwords.
- `mpt3sas_enable_diag_buffer()` pre-registers trace/snapshot/extended buffers at driver load time, including host trace buffer sizing derived from manufacturing page 11.
- `mpt3sas_get_device_count()` and `mpt3sas_send_mctp_passthru_req()` are exported symbols for kernel callers that need to enumerate and send MCTP passthrough commands through MPT adapters.
- Sysfs groups `mpt3sas_host_groups` and `mpt3sas_dev_groups` expose adapter firmware/BIOS/MPI versions, board data, delays, logging knobs, diagnostic trigger pages, host trace buffers, support bitmaps, queue-depth control, SAS address/handle, and SATA NCQ priority controls.
- `ctl_fops` and `ctl_gen2_fops` define ioctl, poll, fasync, and compat ioctl entry points for the mpt3 and mpt2 misc devices.

## Control Flow

The ioctl path starts in `_ctl_ioctl()` for `/dev/mpt3ctl` or `_ctl_mpt2_ioctl()` for `/dev/mpt2ctl`, with compat variants when `CONFIG_COMPAT` is enabled. Both call `_ctl_ioctl_main()` with an MPI-version selector so that user requests are routed only to adapters belonging to the matching device generation. `_ctl_ioctl_main()` copies the common ioctl header, finds the adapter under `gioc_lock`, rejects requests during host recovery, PCI error recovery, driver loading, or host removal, and then serializes through `ioc->ctl_cmds.mutex`.

For `MPT3COMMAND`, the dispatcher copies the command wrapper and enters `_ctl_do_mpt_command()`. That function waits for the IOC to become operational, copies the user MPI request frame up to `data_sge_offset`, chooses an SMID, validates device handles for functions that target a device, allocates coherent DMA memory for any transfer buffers, and posts the command. Posting is function-specific: SCSI and RAID SCSI I/O get sense buffers and normal SGEs; task management uses high-priority SMIDs and may resolve `TaskMID`; NVMe encapsulated requests build PRPs and use the sense buffer area for NVMe error responses; SMP and SAS IO unit control mark link-reset state; MCTP passthrough builds separate H2D and D2H SGEs; toolbox and firmware upload/download use MPI or normal SG builders depending on the tool. Completion arrives through `mpt3sas_ctl_done()`. On timeout, `mpt3sas_check_cmd_timeout()` can request a reset, and the path may escalate to target reset or hard reset. Successful commands copy data-in, reply, and sense/error-response buffers back to user space.

Event handling is split from ioctl dispatch. `MPT3EVENTENABLE` initializes `ioc->event_type[]` and `ioc->event_log`; firmware event callbacks then append matching events to a 200-entry circular log and wake `poll()` or `SIGIO` users. `MPT3EVENTREPORT` copies the log to user space and clears the pending-read flag.

Diagnostic-buffer control has a register/release/read/reregister lifecycle. Registration validates firmware capability, unique IDs, ownership, size alignment, and existing buffer state, then posts an `MPI2_FUNCTION_DIAG_BUFFER_POST` request. Release posts `MPI2_FUNCTION_DIAG_RELEASE` unless a reset already forced release. Read copies a bounded aligned slice from the kernel buffer and can repost the buffer when `MPT3_FLAGS_REREGISTER` is set. Reset callbacks release or mark registered buffers so user space can discover reset-induced release conditions.

The module lifecycle is small but important: `mpt3sas_ctl_init()` registers the misc devices according to `hbas_to_enumerate`, `mpt3sas_ctl_release()` frees per-adapter diagnostic buffers and event logs, and `mpt3sas_ctl_exit()` deregisters the misc devices.

## Dependencies

This file depends on Linux kernel subsystems for misc devices, poll/fasync, uaccess, coherent DMA, PCI, sysfs device attributes, SCSI hosts/devices, mutexes, spinlocks, completions, and wait queues. It includes `mpt3sas_base.h` and `mpt3sas_ctl.h`, and uses many MPI request/reply structures and constants from the MPT firmware interface.

Driver-internal dependencies include the global `mpt3sas_ioc_list` protected by `gioc_lock`, per-adapter `struct MPT3SAS_ADAPTER` fields, base helpers for SMID allocation, request/reply lookup, SG/PRP construction, IOC state checks, hard resets, host diagnostic locking, and sense buffer lookup. It also calls SCSI/transport helpers for device lookup, task management flags, queue-depth changes, RAID device lookup, trigger-page updates, and config page reads.

## Integration Points

- User space integrates through `/dev/mpt3ctl` and `/dev/mpt2ctl` ioctls defined in `mpt3sas_ctl.h`.
- Applications can use `poll()` or async `SIGIO` notification to detect newly logged firmware events.
- Sysfs exposes host attributes through `mpt3sas_host_groups` and device attributes through `mpt3sas_dev_groups`; the core SCSI host registration code is expected to attach these groups.
- Firmware command completion integrates with the base interrupt/callback registry through `ioc->ctl_cb_idx` and `mpt3sas_ctl_done()`.
- Reset paths call `mpt3sas_ctl_pre_reset_handler()`, `mpt3sas_ctl_clear_outstanding_ioctls()`, and `mpt3sas_ctl_reset_done_handler()` to release buffers and unblock outstanding ioctl waiters.
- Other kernel modules can use exported MCTP symbols `mpt3sas_get_device_count()` and `mpt3sas_send_mctp_passthru_req()`.

## Risks

- The ioctl surface copies firmware request frames and pointer-bearing ABI structures from user space; incorrect size, alignment, or pointer validation can lead to failed commands or unsafe data movement. The code checks `_IOC_SIZE`, `data_sge_offset` overflow, copy failures, and some handle ranges, but the path remains high-risk because it deliberately exposes firmware passthrough.
- Only one `ioc->ctl_cmds` command can be pending per adapter. Contention returns `-EAGAIN`, and recovery paths must always reset `ioc->ctl_cmds.status` to avoid wedging management commands.
- Timeout handling can trigger target reset or hard reset. This is correct for a management command that may have affected firmware state, but it means malformed or unlucky ioctls can have broad adapter impact.
- Diagnostic buffer state is spread across several parallel arrays and bitfields. Ownership transitions between driver-allocated, application-owned, registered, released, and reset-released states must stay consistent to prevent leaks, double frees, or stale firmware access.
- Some sysfs store methods accept binary trigger structures or user-selected offsets. Their bounds are local and simple, so callers must know the ABI layout.
- Event logging is a circular buffer with a single pending-read flag; readers can miss historical ordering detail if events wrap before being reported.

## Test/Build Signals

The file is built as part of the `mpt3sas` kernel driver and depends on successful compilation against the kernel SCSI, PCI, miscdevice, debug, DMA, and MPI headers included by `mpt3sas_base.h` and `mpt3sas_ctl.h`. `CONFIG_COMPAT` controls the 32-bit ioctl translation path. Runtime signals include successful miscdevice registration for `mpt3ctl`/`mpt2ctl`, valid ioctl returns for IOC info and event operations, completion of firmware passthrough commands through `mpt3sas_ctl_done()`, readable sysfs attributes under SCSI host/device nodes, trace-buffer post/release/read behavior, and reset recovery that clears pending ioctl state without leaving diagnostic buffers inconsistent.
