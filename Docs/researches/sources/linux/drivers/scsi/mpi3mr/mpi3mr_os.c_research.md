# Research: sources/linux/drivers/scsi/mpi3mr/mpi3mr_os.c

## Purpose

`mpi3mr_os.c` is the Linux OS-facing half of the Broadcom MPI3MR storage-controller driver. It binds the controller to the PCI and SCSI subsystems, translates SCSI mid-layer commands into MPI3 firmware requests, handles operational replies, manages target-device discovery/removal, coordinates firmware events, and provides reset, power-management, and PCI error-recovery behavior.

The file is not the low-level hardware implementation by itself; it orchestrates OS integration around helpers declared through `mpi3mr.h`, such as IOC initialization, resource setup, admin/operational request posting, SAS transport helpers, BSG support, diagnostics, trigger handling, and watchdog/reset services.

## Important APIs and Data Structures

- Module parameters: `prot_mask`, `prot_guard_mask`, `logging_level`, and `max_sgl_entries` tune protection capabilities, debug output, and SGL sizing.
- Global driver state: `mrioc_list`, `mrioc_list_lock`, `mrioc_ida`, `warn_non_secure_ctlr`, and `event_counter` track adapters, stable adapter IDs, non-secure controller warnings, and exported event counts.
- `struct mpi3mr_ioc` is the central per-controller object obtained from `shost_priv()`. This file fills its locks, lists, workqueue, PCI/SCSI pointers, command trackers, queue counts, resource state, target-device state, throttle groups, and reset/error flags.
- `struct scmd_priv` is the per-SCSI-command private area. `mpi3mr_host_tag_for_scmd()` stores the host tag, hardware queue index, SCSI command pointer, chain-buffer indices, and metadata-SG state; `mpi3mr_clear_scmd_priv()` releases chain-buffer bits and marks the command outside driver scope.
- `struct mpi3mr_fwevt` represents queued firmware or driver-generated events. The event path uses `kref`, `list_head`, `work_struct`, `event_id`, `event_data`, `send_ack`, `process_evt`, `discard`, and `pending_at_sml` to safely move events from interrupt/top-half handling into an ordered workqueue.
- `struct mpi3mr_tgt_dev` caches firmware device information keyed primarily by persistent ID and device handle. It records device type, WWID, queue depth, hidden/exposed state, SAS/SATA/PCIe/VD details, enclosure metadata, host target pointer, and throttling/write-same properties.
- Per-target and per-device SCSI private data are allocated in `mpi3mr_target_alloc()` and `mpi3mr_sdev_init()`. `struct mpi3mr_stgt_priv_data` carries dev handle, persistent ID, block/remove flags, throttle group, target pointer, and write-same limits; `struct mpi3mr_sdev_priv_data` stores LUN and target-private linkage.
- Internal command trackers, `struct mpi3mr_drv_cmd`, are initialized by `mpi3mr_init_drv_cmd()` for initialization, host task management, BSG, config, transport, device-removal handshake, and event-ack commands.
- The SCSI host template `mpi3mr_driver_template` wires this file into the SCSI mid-layer through `queuecommand`, target/device allocation and teardown callbacks, scan callbacks, queue-depth handling, error handlers, queue mapping, polling, attributes, and command-private size.
- The PCI driver `mpi3mr_pci_driver` registers the device IDs, probe/remove/shutdown callbacks, PCI error handlers, and PM operations.

## Control Flow

### Driver Load and Probe

`mpi3mr_init()` attaches the SAS transport template, registers the PCI driver, and creates the read-only `event_counter` driver attribute. `mpi3mr_probe()` rejects invalid or tampered controllers via `osintfc_mrioc_security_status()`, allocates a `Scsi_Host`, assigns an adapter ID, initializes all controller locks/lists/command trackers, clamps `max_sgl_entries`, configures host protection settings, creates the ordered firmware-event workqueue, sets up resources, initializes the IOC, configures SCSI host queue limits, calls `scsi_add_host()`, starts `scsi_scan_host()`, and initializes BSG support.

Probe failure paths unwind in reverse order: cleanup IOC/memory/resources, destroy the event workqueue, free the ID, remove from `mrioc_list`, and drop the SCSI host.

### SCSI Command Submission

`mpi3mr_qcmd()` is the main I/O path. It rejects commands when the controller is unrecoverable, device private data is missing, reset/PCI recovery is active, target I/O is blocked, or the target has been removed. For selected recovery cases it synthesizes SCSI status or sense rather than escalating error handling.

For accepted commands, it assigns a host tag with `mpi3mr_host_tag_for_scmd()`, builds MPI3 SCSI I/O flags from data direction, queue priority, CDB length, EEDP/protection state, write-same divert rules, LUN, device handle, and CDB bytes, then builds data and metadata SG lists with `mpi3mr_build_sg_scmd()`. It posts the request to the operational request queue selected from the block multiqueue hardware queue. Large I/O throttling updates controller and throttle-group pending counters and may mark I/O for firmware divert while scheduling a queue-depth reduction event.

### Completion Handling

`mpi3mr_process_op_reply_desc()` decodes success, status, and address reply descriptors. It recovers the original SCSI command from host tag and queue index, updates throttling counters, copies sense data when present, maps MPI IOC/SCSI status into `scmd->result`, maps EEDP errors into sense data, logs detailed errors when enabled, unmaps metadata and data DMA, clears `scmd_priv`, calls `scsi_done()`, and reposts sense buffers.

Invalid host tags or stale completions set `mrioc->invalid_io_comp` after logging descriptor details, because the file relies on `in_lld_scope` and host-tag tracking to prevent completing commands no longer owned by the driver.

### Firmware Events

`mpi3mr_os_handle_events()` is the top-half firmware event dispatcher. It handles some effects immediately, such as target cache creation, temporary I/O blocking, device-removal handshake start, prepare-for-reset request blocking, diagnostic-buffer status changes, energy-pack timeout updates, cable messages, and application log-data capture. Events needing delayed processing or acknowledgement are copied into `struct mpi3mr_fwevt` and queued on `mrioc->fwevt_worker_thread`.

`mpi3mr_fwevt_worker()` calls `mpi3mr_fwevt_bh()`, which removes the event from the list, marks it as `current_event`, skips work when driver processing is stopped or unrecoverable, dispatches by event ID, optionally sends event acknowledgement, and drops references. Bottom-half handlers expose or remove devices, update cached device information, update enclosure records, process SAS/PCIe topology changes, save log data, reduce queue depth for throttled virtual disks, wait for post-reset device refresh, and process host diagnostic buffer trigger data.

Event objects are reference-counted across allocation, list ownership, workqueue ownership, and cancellation. `mpi3mr_cleanup_fwevt_list()` handles removal, shutdown, reset, and deadlock-avoidance cases where an event is already running or waiting inside the SCSI mid-layer.

### Target and Device Management

Device-added events call `mpi3mr_create_tgtdev()`, which updates an existing target cache entry by persistent ID or allocates a new one. `mpi3mr_update_tgtdev()` copies device page 0 data into the cache, determines hidden/non-STL state, configures write-same limits, NVMe MDTS/page-size limits, VD reset/abort timeouts, throttle-group state, and SCSI target private data when available.

`mpi3mr_report_tgtdev_to_host()` exposes non-hidden devices either through `scsi_scan_target()` or the SAS transport path. `mpi3mr_remove_tgtdev_from_host()` removes exposed targets through `scsi_remove_target()` or SAS transport removal, updates private flags, and fires a global device-removal trigger. `mpi3mr_refresh_tgtdevs()` reconciles cached target devices after reset by removing missing/hidden devices and exposing or refreshing surviving devices.

Target allocation, SCSI device initialization/configuration, and teardown synchronize the cached `mpi3mr_tgt_dev` objects with SCSI `starget->hostdata` and `sdev->hostdata`, including queue depth, request timeouts, NVMe queue limits, block flags, and device-private references.

### Error Handling, Reset, and Recovery

The SCSI EH callbacks issue task-management requests or controller reset as appropriate. `mpi3mr_eh_abort()`, `mpi3mr_eh_dev_reset()`, and `mpi3mr_eh_target_reset()` use `mpi3mr_issue_tm()` and verify that the command, LUN, or target no longer has pending commands. `mpi3mr_eh_bus_reset()` can avoid adapter reset for RAID volumes if pending I/O drains. `mpi3mr_eh_host_reset()` invokes the soft reset handler.

`mpi3mr_issue_tm()` builds an MPI3 SCSI task-management request, blocks target I/O during the operation, adjusts timeout for PCIe or VD device-specific values, waits for completion, handles timeout-triggered controller reset, validates response codes, polls pending completions, and refreshes pending-count accounting for target/LUN resets.

Device-removal handshake is asynchronous. Top-half event handlers call `mpi3mr_dev_rmhs_send_tm()`, which issues a target reset task management request or queues delayed work if all handshake slots are busy. Completion flows through `mpi3mr_dev_rmhs_complete_tm()` into an IO Unit Control request and then `mpi3mr_dev_rmhs_complete_iou()`, which retries, clears removal-pending bits, or starts delayed handshakes.

PCI AER recovery is implemented through `mpi3mr_pcierr_error_detected()`, `mpi3mr_pcierr_slot_reset()`, `mpi3mr_pcierr_resume()`, and `mpi3mr_pcierr_mmio_enabled()`. Frozen channels block SCSI requests, stop the watchdog, clean resources, and request slot reset; successful slot reset restores PCI state, recreates resources, and soft-resets the controller.

Suspend, resume, shutdown, and remove paths stop new processing, clean event work, block or unblock SCSI requests as needed, stop/start watchdogs, clean or recreate resources, invalidate device handles, free enclosure/SAS structures, remove targets, and release the SCSI host.

## Dependencies

- Linux PCI core: `pci_driver`, device ID table, config-space reads, device presence checks, AER callbacks, power-management callbacks, and driver attributes.
- Linux SCSI mid-layer: `Scsi_Host`, `scsi_host_template`, `scsi_cmnd`, `scsi_device`, `scsi_target`, scanning/removal, queue-depth changes, sense helpers, task management error handlers, and `scsi_done()`.
- Linux block multiqueue: `blk_mq_unique_tag()`, tagset busy iteration, hardware queue maps, polling map support, request priorities, and request timeouts.
- DMA and scatter-gather APIs: `scsi_dma_map()`, `scsi_dma_unmap()`, `dma_map_sg()`, `dma_unmap_sg()`, `sg_dma_len()`, `sg_dma_address()`, and chain SGE buffers.
- Kernel concurrency primitives: spinlocks, mutexes, atomics, completions, wait queues, workqueues, krefs, IDA, list APIs, bitmaps, and sleep/delay helpers.
- SAS transport APIs and driver-specific SAS helpers are used for SAS host, expander, port, and link maintenance when `sas_transport_enabled` is true.
- MPI3MR internal helpers from the same driver family handle IOC initialization/reinitialization, resource allocation, request posting, reply/sense buffer lookup, BSG, diagnostics, triggers, watchdogs, SAS transport, and reset processing.

## Integration Points

- Module lifecycle: `module_init(mpi3mr_init)` and `module_exit(mpi3mr_exit)`.
- PCI binding: `mpi3mr_pci_driver` with Broadcom SAS4116 and SAS5116 MPI device IDs.
- SCSI host integration: `mpi3mr_driver_template` exposes queueing, scan, target/device, EH, BIOS geometry, queue mapping, polling, and sysfs attribute groups.
- Firmware event interface: `mpi3mr_os_handle_events()` consumes MPI3 event notification replies and sends acknowledgements with `mpi3mr_send_event_ack()` or `mpi3mr_process_event_ack()`.
- Firmware command interface: operational I/O uses `mpi3mr_op_request_post()`, while task management, event ack, and device-removal handshake commands use `mpi3mr_admin_request_post()`.
- SAS transport integration: device exposure/removal chooses between direct SCSI scanning and SAS transport functions depending on device type, topology state, and `non_stl`.
- Diagnostics and application interfaces: log-data events are passed to `mpi3mr_app_save_logdata_th()`, trigger events interact with host diagnostic buffers, and BSG support is initialized/exited during probe/remove.
- Sysfs/driver observability: `event_counter_show()` exports `event_counter`, and logging/debug paths are controlled by `logging_level`.

## Risks

- Reference lifetime is subtle for both firmware events and target devices. Incorrect `kref`/`put` balance, cancellation ordering, or list deletion could leak objects or free them while work/SCSI removal is still active.
- Completion correctness depends on host-tag and queue-index mapping. A stale or corrupt tag can leave commands uncompleted, trigger invalid completion logging, or interact badly with reset paths.
- DMA cleanup must match all partial-failure paths. Metadata SG mappings, regular SCSI DMA mappings, and chain buffer bits are released in different places; failures after partial setup are high risk.
- Reset, event, and SCSI mid-layer interactions can deadlock if a current event is canceled while it is waiting in `scsi_scan_target()` or `scsi_remove_target()`. The `pending_at_sml` and `discard` flags are explicit safeguards.
- Device-removal handshakes share a limited bitmap-backed command pool and delayed list. Errors in retry or clear-bit paths can wedge future removals.
- Throttling state spans global counters, per-throttle-group counters, target-private `io_divert`, and queued queue-depth reduction events. Races or missed counter rollback on post failure could leave devices over-throttled or permanently diverted.
- The qcmd path mutates `scmd->sc_data_direction` for REPORT ZONES on ATA-ZAC devices to avoid firmware/IOMMU issues. This is intentional but sensitive to SCSI/DMA assumptions.
- Security gating in probe returns `1` for invalid/tampered devices rather than a conventional negative errno. Callers tolerate nonzero failure, but diagnostics or future cleanup assumptions should account for this behavior.
- Several recovery paths busy-wait or sleep while flags clear. If reset/probe state flags are not updated by paired code outside this file, remove, suspend, and PCI recovery can stall.

## Test and Build Signals

- A successful kernel build should compile this file only when the surrounding MPI3MR driver objects and `mpi3mr.h` definitions are present. The file requires PCI, SCSI, block-mq, DMA, and SAS transport kernel interfaces.
- Module load success is indicated by the `Loading <driver> version <version>` log, successful SAS transport attach, PCI driver registration, and creation of the `event_counter` driver attribute.
- Probe success is indicated by secure-controller acceptance, `scsi_add_host()` success, `scsi_scan_host()` starting, port enable completion in `mpi3mr_scan_finished()`, watchdog start, and BSG initialization.
- Runtime I/O health signals include successful `mpi3mr_qcmd()` posting, operational completions reaching `mpi3mr_process_op_reply_desc()`, `scsi_done()` calls, stable pending I/O counters, no `invalid_io_comp`, and proper sense/status mapping under error injection.
- Event-path validation should exercise device add/remove, device info/status change, SAS and PCIe topology changes, prepare-for-reset, diagnostic buffer status, log data, energy pack, cable management, queue-depth throttling, and event acknowledgement under limited ack-command resources.
- Reset/recovery tests should cover SCSI abort/LUN reset/target reset/host reset, soft-reset device refresh, removal while an event is in SCSI scan/remove, suspend/resume, shutdown/remove, unrecoverable-controller flushing, and PCI AER frozen/permanent-failure recovery.
- Useful negative signals are `port enable failed`, `Cannot Identify scmd`, `Ran out of sense buffers`, `scsi_dma_map failed`, `Admin Post failed`, task-management timeout, non-secure controller warnings, and persistent `block_io` or throttling states after recovery.
