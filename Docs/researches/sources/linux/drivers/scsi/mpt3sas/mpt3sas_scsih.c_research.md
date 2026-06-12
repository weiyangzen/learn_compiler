# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_scsih.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_796449393936_0001: lines 1-8937
- chunk_4625291ea0ef_0002: lines 8938-14182

## Synthesized Findings

### chunk_796449393936_0001 lines 1-8937

# Chunk Research: chunk_796449393936_0001

Source path: `sources/linux/drivers/scsi/mpt3sas/mpt3sas_scsih.c`
Line range: 1-8937

## Scope

This chunk covers the beginning of the mpt3sas SCSI host layer: module parameters, firmware-event work object allocation, SAS/PCIe/RAID device list helpers, SCSI target/device callbacks, task management, delayed internal command queues, SCSI I/O submission and completion, SAS host/port/expander refresh, internal discovery SCSI commands, SAS device add/remove, and SAS topology/status event handling through the beginning of the PCIe access-status section.

## APIs and Entry Points

- Module/global configuration is declared near the top: `logging_level`, `max_sectors`, `missing_delay`, `max_lun`, `hbas_to_enumerate`, `diag_buffer_enable`, `disable_discovery`, `prot_mask`, `enable_sdev_max_qd`, `issue_scsi_cmd_to_bringup_drive`, `multipath_on_hba`, `host_tagset_enable`, and `command_retry_count`. `_scsih_set_debug_level()` updates every adapter in `mpt3sas_ioc_list`.
- Exported or externally visible helper APIs in this range include `mpt3sas_get_port_by_id()`, `mpt3sas_get_vphy_by_phy()`, `__mpt3sas_get_sdev_by_rphy()`, `__mpt3sas_get_sdev_by_addr()`, `mpt3sas_get_sdev_by_addr()`, `mpt3sas_get_sdev_by_handle()`, `mpt3sas_device_remove_by_sas_address()`, `mpt3sas_get_pdev_by_handle()`, `mpt3sas_raid_device_find_by_handle()`, `mpt3sas_scsih_expander_find_by_handle()`, `mpt3sas_scsih_expander_find_by_sas_address()`, `mpt3sas_scsih_scsi_lookup_get()`, `mpt3sas_scsih_change_queue_depth()`, `mpt3sas_scsih_set_tm_flag()`, `mpt3sas_scsih_clear_tm_flag()`, `mpt3sas_scsih_issue_tm()`, `mpt3sas_scsih_issue_locked_tm()`, `mpt3sas_send_trigger_data_event()`, `mpt3sas_port_enable_complete()`, `mpt3sas_check_for_pending_internal_cmds()`, and `mpt3sas_expander_remove()`.
- SCSI mid-layer callbacks implemented here include target allocation/destruction (`scsih_target_alloc()`, `scsih_target_destroy()`), device init/configure/destroy (`scsih_sdev_init()`, `scsih_sdev_configure()`, `scsih_sdev_destroy()`), queue-depth changes, BIOS geometry, queue command (`scsih_qcmd()`), and error-handler callbacks (`scsih_abort()`, `scsih_dev_reset()`, `scsih_target_reset()`, `scsih_host_reset()`).
- Firmware/internal callbacks in this chunk include `_scsih_tm_done()`, `_scsih_tm_tr_complete()`, `_scsih_sas_control_complete()`, `_scsih_tm_volume_tr_complete()`, `_scsih_done()`, and `_scsih_io_done()`. Callback registration and the `scsi_host_template` that wires SCSI callbacks appear later in the same file outside this chunk.
- Internal discovery/probe helpers build synthetic SCSI commands via `_scsi_send_scsi_io()`, then classify replies with `_scsih_determine_disposition()`. Wrappers send `REPORT_LUNS`, `START_STOP`, `TEST_UNIT_READY`, and ATA pass-through identify-device commands.

## Control Flow

- Boot-device detection is performed only during driver load. `_scsih_determine_boot_device()` compares SAS, PCIe, or RAID identifiers against BIOS page 2 requested, alternate, and current boot-device forms, then stores pointers in `ioc->req_boot_device`, `ioc->req_alt_boot_device`, and `ioc->current_boot_device`.
- Device lookup helpers follow a common pattern: locked `__...` helpers assert the relevant spinlock and increment object references; public wrappers acquire `sas_device_lock` or `pcie_device_lock`. Device add/remove paths depend on callers balancing `sas_device_put()` or `pcie_device_put()`.
- SAS device add flow: `_scsih_add_device()` reads SAS device page 0, validates end-device and access status, skips duplicates, optionally waits for target readiness, allocates `_sas_device`, fills topology/enclosure/port fields, and places the device either on `sas_device_init_list` during discovery or `sas_device_list` otherwise. `_scsih_sas_device_add()` adds a transport port and clears `pend_os_device_add` when SCSI target creation succeeds.
- SAS remove flow: topology delete paths call `_scsih_device_remove_by_handle()` or `mpt3sas_device_remove_by_sas_address()`, which remove the object from the list under lock, call `_scsih_remove_device()` outside the lock, then drop the extra reference. `_scsih_remove_device()` marks target private data deleted, unblocks any blocked I/O, invalidates the target handle, turns off IBM PFA LEDs if needed, and removes the transport port unless drives are hidden.
- SCSI command submission flow in `scsih_qcmd()` validates device private data, host removal/recovery state, invalid handles, deleted targets, TM busy state, and SATL ATA serialization. It builds an MPI SCSI I/O request, sets protection/EEDP fields, copies the CDB, builds SGEs, optionally enables direct I/O for WarpDrive, and posts the SMID through default, SCSI I/O, or fast-path posting functions.
- SCSI completion flow in `_scsih_io_done()` retrieves the command by SMID, clears SATL pending state, handles direct-I/O fallback to volume I/O, copies autosense data, emits SMART/PFA events on ASC 0x5d, maps IOC/SCSI status to Linux `scmd->result`, logs detailed error context when requested, unmaps DMA, frees the SMID, and calls `scsi_done()`.
- Error-handler task management flow: abort/device-reset/target-reset callbacks extract the target handle, choose PCIe protocol-level or SAS link-reset method where applicable, then call `mpt3sas_scsih_issue_locked_tm()`. `mpt3sas_scsih_issue_tm()` allocates a high-priority SMID, sends `MPI2_FUNCTION_SCSI_TASK_MGMT`, waits for `_scsih_tm_done()`, may force a hard reset on IOC fault/coredump/doorbell conditions, and post-processes target/LUN reset by checking whether commands remain outstanding.
- Removal handshake flow: `_scsih_tm_tr_send()` marks the target deleted, invalidates the target handle, unblocks I/O, posts a target reset on the high-priority queue, and sets `device_remove_in_progress`. `_scsih_tm_tr_complete()` follows the target-reset completion by issuing `MPI2_SAS_OP_REMOVE_DEVICE` through a SAS I/O unit control request. If no SMID is available, target reset and SAS-control requests are queued on delayed lists and later drained by `_scsih_check_for_pending_tm()` and `mpt3sas_check_for_pending_internal_cmds()`.
- Firmware event queue flow: `_scsih_fw_event_add()` reference-counts a `fw_event_work`, appends it to `ioc->fw_event_list`, and queues work on `ioc->firmware_event_thread`. `_scsih_fw_event_requeue()` schedules delayed work for retry. `_scsih_fw_event_cleanup_queue()` marks current events ignored during reset cleanup, drains queued events, handles special port-enable cleanup state, and cancels outstanding work when safe.
- SAS topology flow: `_scsih_sas_topology_change_event()` refreshes the SAS host/ports, optionally adds expanders, maps expander/host parent handles to SAS addresses and ports, updates transport links, adds devices on target-add/link-change, converts certain pending link-change cases into add events, removes devices on target-not-responding, and removes expanders on expander-not-responding. It returns a requeue indication when a newly added device is still busy.
- SAS status change flow through this chunk only toggles `target_priv_data->tm_busy` for internal device reset start/complete events when firmware revision supports the completion event. The debug printer maps many SAS status reasons, but full firmware dispatch is outside this line range.

## State and Data Structures

- `struct fw_event_work` carries queued firmware events, retry counters, delayed-work state, device handle, event code, ignore flag, and variable event payload. Lifetime is managed with `kref`; list and workqueue references are explicit.
- `struct _scsi_io_transfer` is the local packet format for internal discovery I/O. It stores handle, RAID passthrough flag, DMA direction/address/length, CDB, LUN, timeout, reply validity, sense bytes, IOC/SCSI status, log info, and transfer length.
- Adapter-global state heavily used in this chunk includes `sas_device_list`, `sas_device_init_list`, `pcie_device_list`, `pcie_device_init_list`, `raid_device_list`, `sas_expander_list`, `enclosure_list`, `port_table_list`, `fw_event_list`, delayed TM/SAS-control/EventAck lists, `tm_cmds`, `scsih_cmds`, `port_enable_cmds`, `current_event`, and bitmap state such as `pd_handles`, `pend_os_device_add`, `device_remove_in_progress`, and `blocking_handles`.
- Per-target/device state includes `MPT3SAS_TARGET` fields `handle`, `sas_address`, `port`, `flags`, `tm_busy`, `deleted`, `sas_dev`, `pcie_dev`, `raid_device`, and `num_luns`; `MPT3SAS_DEVICE` fields include `lun`, `configured_lun`, `block`, `deleted`, `ignore_delay_remove`, `ata_command_pending`, `tlr_snoop_check`, and queue/NCQ flags.
- SAS topology state is split between `ioc->sas_hba`, `struct hba_port`, `struct virtual_phy`, `_sas_node` expanders, and `_sas_phy` entries. Port refresh marks old ports/vphys dirty, reconstructs current port tables from config pages, matches entries by SAS address/phy mask/port id, moves virtual phys between ports, and deletes stale dirty entries.
- RAID state is represented by `_raid_device` entries and Linux raid-class templates. Configuration reads populate volume type, number of physical disks, and underlying device info, then configure queue depth, RAID level, resync percent, and raid state.
- NVMe/PCIe state appears in lookup and SCSI configure paths: `pcie_device->shutdown_latency` contributes to `ioc->max_shutdown_latency`; PCIe SCSI devices set target flags and fast-path flags; NVMe queue depth and `nvme_mdts` cap the SCSI device queue limits. Full PCIe add/remove implementation starts after this chunk.

## Dependencies

- Kernel subsystems: SCSI mid-layer (`scsi_device`, `scsi_target`, `Scsi_Host`, queue depth, error handling, `scsi_done()`), blk-mq tags, DMA mapping/coherent allocation, workqueues/delayed work, krefs, spinlocks/mutexes/completions, PCI device metadata, SAS transport, and raid class.
- mpt3sas internal layers: `mpt3sas_base_*` for SMID allocation, message frames, reply lookup, interrupts, hard resets, enclosure processor commands, sense buffers, SGE construction, and IOC wait/state checks; `mpt3sas_config_*` for SAS/PCIe/RAID/BIOS/manufacturing config pages; `mpt3sas_transport_*` for ports, phys, rphys, links, and removals; `mpt3sas_ctl_add_to_event_log()`, trigger helpers, direct-I/O helpers, and debug/log macros.
- MPI protocol definitions are central: SCSI I/O, task management, SAS I/O unit control, EventAck, SAS topology/status, PCIe topology/access, RAID volume/PD pages, BIOS boot-device forms, IOC status values, SCSI state/status bits, and SAS/PCIe device info flags.
- Later code outside this chunk is required to see callback registration, firmware event dispatch, PCIe topology add/remove, expander node destruction, init/remove/shutdown flows, and final SCSI host template wiring.

## Risks and Edge Cases

- Reference ownership is subtle. Locked lookup helpers increment object references, and destroy/remove paths often drop both lookup and target-held references. Any caller that skips a `put()` or uses a referenced object after releasing a lock must be audited carefully.
- Several paths read or mutate target private data after looking up `sas_device->starget` or `pcie_device->starget`; this relies on SCSI target lifetime and driver locking assumptions that are not fully local to this chunk.
- `_scsih_sdev_configure()` drops its SAS device reference before the SATA identify-device call that writes `sas_device->ssd_device`; this visible ordering looks risky from the chunk alone and needs cross-checking with current upstream code or surrounding lifetime guarantees.
- Internal command state machines use single shared `ioc->tm_cmds` and `ioc->scsih_cmds` objects guarded by mutexes and completions. Timeouts can issue target resets, retry, or hard reset the adapter, so stale completion and SMID reuse behavior is a high-risk area.
- Delayed removal queues (`delayed_tr_list`, `delayed_tr_volume_list`, `delayed_sc_list`, `delayed_event_ack_list`) are manipulated from completion context without obvious local locking in every path. Correctness depends on interrupt-context serialization and broader adapter rules.
- Device removal intentionally unblocks I/O and invalidates handles before transport removal. Commands racing through `scsih_qcmd()` may see deleted flags, invalid handles, SATL pending bits, or block state in different orders.
- Topology handling mutates firmware event payloads in place when converting pending PHY-change events into target-add events. Requeue logic stores per-entry retry counters in `fw_event->retries`, so payload lifetime and retry-array sizing are important.
- Port/vphy refresh has allocation and early-return paths; one early return after allocating the temporary port table does not free it in the visible code. The broader file may rely on reset teardown cleanup, but this chunk alone exposes a likely leak path.
- Discovery readiness loops can run for `command_retry_count` iterations, send TUR/START_UNIT/REPORT_LUNS, and sleep while devices become ready. This can delay event processing and scan completion, especially with many busy devices.
- Access-status handling treats PCIe `DEVICE_BLOCKED` as non-fatal and allows internal-list addition but not SCSI exposure. The full effect is outside this chunk because PCIe add starts later.

## Unresolved Cross-Chunk References

- `_firmware_event_work()` and `_firmware_event_work_delayed()` are only declared and queued in this range; their dispatch logic is later in the file.
- `_scsih_pcie_device_remove_from_sml()`, `_scsih_pcie_check_device()`, and `_scsih_pcie_add_device()` are declared or begin just beyond this range, so PCIe removal/add behavior is incomplete here.
- `_scsih_expander_node_remove()` is called by `mpt3sas_expander_remove()` but implemented later.
- `mpt3sas_scsih_is_pcie_scsi_device()` is used to choose PCIe/NVMe task-management behavior, but its implementation is outside this chunk.
- Firmware ISR event callback registration and event-to-worker allocation are outside this chunk; only the queued-work object model and several event handlers are visible here.
- Driver probe/init/remove/shutdown flows, callback-index registration, and `mpt2sas_driver_template`/`mpt3sas_driver_template` definitions are outside this chunk, so the exact public wiring of these callbacks is unresolved.


### chunk_4625291ea0ef_0002 lines 8938-14182

# Chunk Research: chunk_4625291ea0ef_0002

Source path: `sources/linux/drivers/scsi/mpt3sas/mpt3sas_scsih.c`
Line range: 8938-14182

## Scope

This chunk is the final 5,245-line slice of `mpt3sas_scsih.c`. It starts in the tail of `_scsih_sas_device_status_change_event_debug()` at the formatted status print, then covers SAS/PCIe/IR firmware-event handling, post-reset device reconciliation, shutdown/remove/power-management paths, PCI error recovery, PCI device matching, SCSI host templates, driver probe, and module init/exit.

The chunk is not standalone C because line 8938 is inside a function opened before the range. From line 8953 onward, all visible function and table definitions are complete through `module_exit(_mpt3sas_exit)`.

## APIs And Data Defined

Visible exported or cross-file functions:

- `mpt3sas_scsih_pre_reset_handler(struct MPT3SAS_ADAPTER *ioc)` logs the pre-reset callback.
- `mpt3sas_scsih_clear_outstanding_scsi_tm_commands(struct MPT3SAS_ADAPTER *ioc)` marks pending internal SCSI/TM commands as reset, frees their SMIDs, completes waiters, clears pending add/remove bitmaps, cleans firmware events, and flushes running commands.
- `mpt3sas_scsih_reset_done_handler(struct MPT3SAS_ADAPTER *ioc)` refreshes port/vphy state, prepares all devices as deleted, rebuilds enclosure state, marks responding SAS/PCIe/RAID/expander objects, and schedules error-recovery deletion logic after reset.
- `mpt3sas_scsih_event_callback(struct MPT3SAS_ADAPTER *ioc, u8 msix_index, u32 reply)` is the interrupt-time firmware event callback. It validates the event reply, does quick in-ISR filtering/preprocessing, allocates `fw_event_work`, copies event payload data, and queues work for user-context processing.

Static firmware-event and device-management helpers:

- SAS status/debug and reset-busy handling: `_scsih_sas_device_status_change_event_debug()`, `_scsih_sas_device_status_change_event()`.
- PCIe/NVMe discovery and topology: `_scsih_check_pcie_access_status()`, `_scsih_pcie_device_remove_from_sml()`, `_scsih_pcie_check_device()`, `_scsih_pcie_add_device()`, `_scsih_pcie_topology_change_event_debug()`, `_scsih_pcie_topology_change_event()`, `_scsih_pcie_device_status_change_event_debug()`, `_scsih_pcie_device_status_change_event()`, `_scsih_pcie_enumeration_event()`.
- Enclosure and SAS broadcast/discovery events: `_scsih_sas_enclosure_dev_status_change_event_debug()`, `_scsih_sas_enclosure_dev_status_change_event()`, `_scsih_sas_broadcast_primitive_event()`, `_scsih_sas_discovery_event()`, `_scsih_sas_device_discovery_error_event()`.
- Integrated RAID helpers/events: `_scsih_ir_fastpath()`, `_scsih_reprobe_lun()`, `_scsih_sas_volume_add()`, `_scsih_sas_volume_delete()`, `_scsih_sas_pd_expose()`, `_scsih_sas_pd_hide()`, `_scsih_sas_pd_delete()`, `_scsih_sas_pd_add()`, `_scsih_sas_ir_config_change_event_debug()`, `_scsih_sas_ir_config_change_event()`, `_scsih_sas_ir_volume_event()`, `_scsih_sas_ir_physical_disk_event()`, `_scsih_sas_ir_operation_status_event_debug()`, `_scsih_sas_ir_operation_status_event()`.
- Reset reconciliation and rescan: `_scsih_prep_device_scan()`, `_scsih_update_device_qdepth()`, `_scsih_mark_responding_sas_device()`, `_scsih_create_enclosure_list_after_reset()`, `_scsih_search_responding_sas_devices()`, `_scsih_mark_responding_pcie_device()`, `_scsih_search_responding_pcie_devices()`, `_scsih_mark_responding_raid_device()`, `_scsih_search_responding_raid_devices()`, `_scsih_mark_responding_expander()`, `_scsih_search_responding_expanders()`, `_scsih_remove_unresponding_devices()`, `_scsih_refresh_expander_links()`, `_scsih_scan_for_devices_after_reset()`.
- Firmware workqueue plumbing: `_mpt3sas_fw_work()`, `_firmware_event_work()`, `_firmware_event_work_delayed()`.
- Removal, shutdown, and probe helpers: `_scsih_expander_node_remove()`, `_scsih_nvme_shutdown()`, `_scsih_ir_shutdown()`, `_scsih_get_shost_and_ioc()`, `scsih_remove()`, `scsih_shutdown()`, `_scsih_probe_boot_devices()`, `_scsih_probe_raid()`, `get_next_sas_device()`, `sas_device_make_active()`, `_scsih_probe_sas()`, `get_next_pcie_device()`, `pcie_device_make_active()`, `_scsih_probe_pcie()`, `_scsih_probe_devices()`.
- SCSI scan and queue callbacks: `scsih_scan_start()`, `_scsih_complete_devices_scanning()`, `scsih_scan_finished()`, `scsih_map_queues()`.
- PCI/PM and driver lifecycle: `_scsih_determine_hba_mpi_version()`, `_scsih_probe()`, `scsih_suspend()`, `scsih_resume()`, `scsih_pci_error_detected()`, `scsih_pci_slot_reset()`, `scsih_pci_resume()`, `scsih_pci_mmio_enabled()`, `scsih_init()`, `scsih_exit()`, `_mpt3sas_init()`, `_mpt3sas_exit()`.

Static data and registration structures:

- `mpt2sas_driver_template` and `mpt3sas_driver_template` are the `scsi_host_template` instances for SAS 2.0 and SAS 3.x generation HBAs. Both bind queueing, target/device allocation, scan, queue-depth, error-handler, and BIOS callbacks; the mpt3 template additionally provides blk-mq queue mapping and polling callbacks.
- `mpt2sas_raid_functions` and `mpt3sas_raid_functions` define RAID transport callbacks for state/resync reporting.
- `mpt3sas_pci_table` lists supported Broadcom/LSI/ATTO PCI IDs and exports them through `MODULE_DEVICE_TABLE`.
- `_mpt3sas_err_handler` wires PCI error recovery callbacks.
- `scsih_pm_ops` wires suspend/resume callbacks.
- `mpt3sas_driver` wires the PCI driver name, ID table, probe/remove/shutdown, error handlers, and PM ops.
- `module_init(_mpt3sas_init)` and `module_exit(_mpt3sas_exit)` register the module lifecycle entry points.

## Control Flow

Firmware event flow starts in interrupt context at `mpt3sas_scsih_event_callback()`. It returns early for PCI error recovery, invalid reply pointers, ignored/default event classes, non-AEN broadcast primitives, busy broadcast AENs, and topology events during host reset. For events it handles, it may run quick prechecks such as topology delete/remove detection, IR unhide/delete checks, SAS device reset-busy updates, temperature warnings, active-cable notices, or WarpDrive log decoding. It then allocates a `fw_event_work`, optionally allocates a per-entry retry array for SAS or PCIe topology events, copies event data, sets metadata, queues it, drops its reference, and returns `1` so the base interrupt path can free the message frame.

Queued firmware work is centralized in `_mpt3sas_fw_work()`. It removes the work item from the driver list, drops ignored work when host removal or PCI error recovery is active, then dispatches by `fw_event->event`. Topology add handlers can return a retry request; in those cases the work item is requeued after 1000 ms and the current-event pointer is cleared without final `fw_event_work_put()`. The reset-recovery pseudo-event `MPT3SAS_REMOVE_UNRESPONDING_DEVICES` waits for SCSI host recovery to clear, removes objects not marked responding, cleans dirty virtual PHY/port entries, updates queue depths on gen35 controllers, rescans devices from config pages, completes driver-load scanning if needed, and recalculates NVMe shutdown latency.

PCIe topology handling decodes per-port `PortStatus`. Link-rate-change events call `_scsih_pcie_check_device()` and can be converted into add events when a pending OS add exists but no device object is found. Add events call `_scsih_pcie_add_device()` and use `fw_event->retries[i]` to defer busy devices. Not-responding events remove by handle. `_scsih_pcie_add_device()` reads PCIe device pages, validates presence/access status and device type, skips duplicates, optionally reads PCIe device page 2 for NVMe reset timeout and maximum transfer metadata, waits for devices to become ready when configured, creates a `_pcie_device`, fills topology/enclosure/NVMe fields, and appends it to either the init list or active list depending on discovery state.

SAS broadcast primitive handling blocks all I/O, walks outstanding SCSI I/O under `scsi_lookup_lock`, issues QUERY_TASK TM requests for non-volume, non-RAID-component, non-PCIe SAS devices, aborts tasks still owned outside the IOC/target, retries bounded loops for transient failures, then unblocks devices unless host recovery is active. `broadcast_aen_busy` and `broadcast_aen_pending` coordinate nested broadcast AENs.

Integrated RAID event flow maps IR configuration and state events to SCSI/transport visibility changes. Volume create/add events allocate `_raid_device` objects and optionally call `scsi_add_device()`. Volume delete/remove events mark target-private data deleted, remove list objects, and remove SCSI targets. Physical disk hide/expose/add/delete paths update `pd_handles`, volume associations, `MPT_TARGET_FLAGS_RAID_COMPONENT`, IR fastpath state, transport links, and SCSI reprobe visibility. Volume and physical-disk state events add devices when firmware reports online/degraded/optimal-style states and remove volumes on missing/failed states.

Reset done handling uses a two-phase reconciliation. `_scsih_prep_device_scan()` first marks every target as deleted. The search functions enumerate config pages for SAS end devices, PCIe devices, RAID volumes, and expanders, marking matching in-memory objects as `responding`, clearing deletion/TM-busy flags, refreshing changed handles, enclosure metadata, and link information. `_scsih_remove_unresponding_devices()` then prunes any still-unmarked devices/expanders/volumes and unblocks all devices. `_scsih_scan_for_devices_after_reset()` reads expander, physical disk, volume, SAS end-device, and PCIe device config pages to add objects missing after reset, retrying add helpers for busy devices.

Driver probe flow is `_mpt3sas_init()` -> `pci_register_driver()` -> `_scsih_probe()`. Module init attaches SAS and RAID transport templates subject to `hbas_to_enumerate`, registers callback handlers and debugfs, initializes control support, then registers the PCI driver. `_scsih_probe()` classifies the PCI device into MPI2/MPI25/MPI26, allocates the correct SCSI host template, initializes many `MPT3SAS_ADAPTER` fields, locks, lists, queue/protection parameters, firmware event workqueue, host tagset and queue-map settings, attaches base resources, configures drive hiding, adds the SCSI host, starts scanning, and sets up debugfs. Failure labels unwind base attachment, workqueue allocation, global IOC list membership, and the SCSI host reference.

SCSI scan flow starts with `scsih_scan_start()`, which enables diagnostic buffers and issues `mpt3sas_port_enable()` unless discovery is disabled. `scsih_scan_finished()` polls for port-enable completion, IOC fault/coredump, reset, timeout, and start-scan failure. On success it calls `_scsih_complete_devices_scanning()`, which moves init-list devices into SCSI/SAS visibility through `_scsih_probe_devices()`, starts the watchdog, and clears `is_driver_loading`.

Removal and shutdown flow first sets `ioc->remove_host`, pauses or flushes work as needed, cleans the firmware-event queue and workqueue, restores IOC page 1 for Aero IOC, performs IR/NVMe shutdown as appropriate, removes SAS/RAID/PCIe targets and ports, frees port/PHY data, detaches base resources, releases control/debugfs state, removes the IOC from the global list, and drops the SCSI host reference. Shutdown additionally masks interrupts, stops watchdog, does a soft reset, frees IRQs, and disables MSI-X.

Power-management and PCI error flows block SCSI where needed, stop/start the watchdog, free or remap resources, trigger hard resets on resume/slot reset, and coordinate `pci_error_recovery` so event paths ignore work while PCI recovery owns the device.

## State And Data Effects

Important `MPT3SAS_ADAPTER` fields mutated in this chunk include:

- Device collections: `sas_device_list`, `sas_device_init_list`, `pcie_device_list`, `pcie_device_init_list`, `raid_device_list`, `sas_expander_list`, `enclosure_list`, `port_table_list`, and `sas_hba.sas_port_list`.
- Device identity counters and configuration: `sas_id`, `pcie_target_id`, `max_shutdown_latency`, `max_nvme_qd`, queue-depth limits, `hba_mpi_version_belonged`, `is_gen35_ioc`, `is_aero_ioc`, `is_warpdrive`, `is_mcpu_endpoint`, `hide_drives`, `hide_ir_msg`, `multipath_on_hba`, `combined_reply_queue`, `combined_reply_index_count`, and `drv_support_bitmap`.
- Recovery/control flags: `remove_host`, `pci_error_recovery`, `shost_recovery`, `start_scan`, `start_scan_failed`, `wait_for_discovery_to_complete`, `is_driver_loading`, `broadcast_aen_busy`, `broadcast_aen_pending`, and `current_event`.
- Command state: `scsih_cmds.status/smid/done/reply`, `tm_cmds.status/smid/done/reply`, `port_enable_cmds.status`.
- Bitmaps: `pend_os_device_add`, `device_remove_in_progress`, and `pd_handles`.
- Workqueue and callback indices: `firmware_event_thread`, `scsi_io_cb_idx`, `tm_cb_idx`, `ctl_cb_idx`, `base_cb_idx`, `port_enable_cb_idx`, `transport_cb_idx`, `scsih_cb_idx`, `config_cb_idx`, `tm_tr_cb_idx`, `tm_tr_volume_cb_idx`, and `tm_sas_control_cb_idx`.

Object-level state effects include setting `_sas_device`, `_pcie_device`, `_raid_device`, `_sas_node`, and `MPT3SAS_TARGET` fields such as `responding`, `deleted`, `tm_busy`, `handle`, `access_status`, `slot`, `enclosure_handle`, `enclosure_logical_id`, `enclosure_level`, `connector_name`, `volume_handle`, `volume_wwid`, `percent_complete`, `reset_timeout`, `shutdown_latency`, `nvme_mdts`, and RAID-component/PCIe/volume flags.

External side effects include SCSI target/device add/remove/reprobe operations, SAS transport port add/remove/link updates, RAID class/transport registration, PCI driver registration, PCI resource mapping/freeing, interrupt masking/freeing, MSI-X disable, watchdog start/stop, hard/soft IOC reset, debugfs setup/teardown, and kernel logging.

Concurrency is managed with adapter spinlocks (`sas_device_lock`, `pcie_device_lock`, `raid_device_lock`, `sas_node_lock`, `scsi_lookup_lock`, `fw_event_lock`, `gioc_lock`) and mutexes (`scsih_cmds.mutex`, `tm_cmds.mutex`). Some list removals intentionally move objects to temporary lists before running removal functions outside locks.

## Dependencies

This chunk depends heavily on earlier definitions in the same file and on mpt3sas subsystem headers:

- Data types: `struct MPT3SAS_ADAPTER`, `struct fw_event_work`, `struct _sas_device`, `struct _pcie_device`, `struct _raid_device`, `struct _sas_node`, `struct _sas_port`, `struct _enclosure_node`, `struct hba_port`, `struct MPT3SAS_TARGET`, `struct MPT3SAS_DEVICE`, and `struct scsiio_tracker`.
- MPI request/reply/event/config structures and constants: SAS, PCIe, IR, enclosure, topology, event, RAID action, IO unit control, IOC status, IOC facts, PCI IDs, and device page constants from MPI headers.
- Earlier local helpers: reference helpers for SAS/PCIe device objects, `_scsih_fw_event_add/del/requeue/cleanup`, `_scsih_add_device()`, `_scsih_remove_device()`, `_scsih_pcie_device_add/init_add/remove/remove_by_handle/remove`, `_scsih_device_remove_by_handle()`, `_scsih_sas_device_remove()`, `_scsih_sas_topology_change_event()`, `_scsih_check_topo_delete_events()`, `_scsih_check_pcie_topo_remove_events()`, `_scsih_check_ir_config_unhide_events()`, `_scsih_check_volume_delete_events()`, `_scsih_wait_for_target_to_become_ready()`, `_scsih_is_end_device()`, `_scsih_is_nvme_pciescsi_device()`, `mpt3sas_scsih_is_pcie_scsi_device()`, boot-device selection, queue-depth callbacks, TM completion callbacks, and SCSI command completion callbacks.
- Base/config/transport/control APIs from sibling mpt3sas files: `mpt3sas_base_*`, `mpt3sas_config_*`, `mpt3sas_transport_*`, `mpt3sas_ctl_*`, `mpt3sas_trigger_event()`, `mpt3sas_process_trigger_data()`, and `mpt3sas_init_warpdrive_properties()`.
- Linux kernel subsystems: SCSI mid-layer (`scsi_add_device`, `scsi_remove_target`, `scsi_scan_host`, `scsi_block_requests`, `scsi_unblock_requests`, `scsi_host_template`), SAS transport (`sas_attach_transport`, `sas_remove_host`, `sas_release_transport`), RAID class (`raid_class_attach`, `raid_class_release`), PCI core and PCI error recovery, workqueues, completions, krefs, lists, spinlocks, mutexes, blk-mq queue mapping, module init/exit, and power-management macros.
- Module parameters and global values declared earlier in the file: `disable_discovery`, `issue_scsi_cmd_to_bringup_drive`, `missing_delay`, `diag_buffer_enable`, `hbas_to_enumerate`, `multipath_on_hba`, `host_tagset_enable`, `max_lun`, `max_sectors`, `prot_mask`, `enable_sdev_max_qd`, `mpt2_ids`, `mpt3_ids`, and transport/RAID template pointers.

## Risks And Invariants

- The first visible line is inside `_scsih_sas_device_status_change_event_debug()`. Any chunk-local analysis must account for the missing switch/function opener above line 8938.
- PCIe add/remove paths depend on refcount correctness around `pcie_device_get/put()` and list ownership. Several paths remove from lists and then call removal functions outside locks; changing that ordering can introduce use-after-free, double-put, or deadlock bugs.
- `_scsih_pcie_device_remove_from_sml()` skips `scsi_remove_target()` for `MPI26_PCIEDEV0_ASTATUS_DEVICE_BLOCKED`, so blocked devices can remain internal-only. Callers must preserve this distinction.
- `_scsih_pcie_check_device()` assumes `pcie_device->starget` is valid when the handle changes. If a listed object can exist without `starget`, this path would dereference a null `starget`.
- `_scsih_sas_broadcast_primitive_event()` releases and reacquires `scsi_lookup_lock` around TM commands while using `scmd`, `sdev`, and tracker state. The surrounding SCSI command lifetime rules are an important hidden invariant from earlier code.
- Reset reconciliation uses `responding` as a transient mark bit. Search functions must run before `_scsih_remove_unresponding_devices()`, and successful paths must reset marks back to `0`; otherwise devices can be wrongly retained or removed after reset.
- `mpt3sas_scsih_clear_outstanding_scsi_tm_commands()` frees SMIDs and completes waiters for pending internal commands. Callers must ensure command frames are not subsequently completed as normal without respecting `MPT3_CMD_RESET`.
- Firmware-event allocation handles SAS topology retry allocation by freeing `fw_event->event_data` before `fw_event_work_put()`, while PCIe topology failure only calls `fw_event_work_put()`. The ownership contract of `alloc_fw_event_work()` and `fw_event_work_put()` is therefore sensitive to local changes.
- `mpt3sas_scsih_event_callback()` does some state mutation in interrupt context (`broadcast_aen_busy`, pending counters, topology prechecks, SAS TM busy updates). Any added blocking operation or sleeping allocation here would be unsafe.
- Several loops over firmware config pages are intentionally open-ended until config access fails or IOC status stops being success. Broken firmware, stale handles, or incorrect next-handle updates can produce long scans or missed devices.
- `_scsih_create_enclosure_list_after_reset()` frees the old enclosure list, then returns on the first config-page failure. A partial rebuild leaves later enclosure-dependent metadata unresolved.
- IR volume/PD handling assumes firmware reason/state codes map cleanly to SCSI visibility. Foreign configs, WarpDrive mode, and low/high volume mapping affect whether SAS or RAID devices are exposed first.
- Shutdown and remove destroy the firmware workqueue after cleanup. Workqueue pointers are nulled under `fw_event_lock`; event producers must honor that state to avoid queueing after teardown.
- `_scsih_probe()` has many failure labels and early returns. Any new allocation or registration must be paired with the correct unwind path, especially after adding the IOC to `mpt3sas_ioc_list`.
- `scsih_scan_finished()` times out port enable after 300 seconds and can mark `remove_host` on start-scan failure. Changing its return behavior changes SCSI mid-layer discovery completion semantics.
- Host tagset queue mapping depends on `reply_queue_count`, `iopoll_q_start_index`, and `high_iops_queues`. Invalid values can produce zero queues and trigger `BUG_ON()` in the default map.
- PCI ID classification in `_scsih_determine_hba_mpi_version()` and `mpt3sas_pci_table` must stay aligned. A table entry without matching version classification will probe then fail with `-ENODEV`; classification without a table entry will not bind.
- Module exit releases RAID/SAS transport templates according to `hbas_to_enumerate`. Init failure paths do not mirror every later init step in a single place, so transport-template unwind order is important.

## Unresolved Cross-Chunk References

- The start of `_scsih_sas_device_status_change_event_debug()` is in the previous chunk. Its full switch over SAS device status reason codes begins before line 8938.
- Core device object definitions, refcount helpers, list add/remove helpers, event work allocation, and most SCSI command/TM handling are defined earlier in this file and are required to prove memory lifetime and lock ordering.
- `_scsih_sas_topology_change_event()`, topology precheck helpers, and SAS add/remove helpers are outside this range, so SAS topology behavior is only visible here through the central firmware-event dispatcher.
- The hardware-facing semantics of MPI constants and config pages come from MPI headers outside this file. This chunk shows how values are used but not their bit layouts beyond visible masks and names.
- `mpt3sas_base_*`, `mpt3sas_config_*`, `mpt3sas_transport_*`, and `mpt3sas_ctl_*` implementations are in sibling source files; return-code, locking, and sleeping-context guarantees are not fully visible here.
- Callback functions registered in `scsih_init()` (`_scsih_io_done`, `_scsih_tm_done`, `_scsih_done`, transport/control/config completions, TM transport completions) are defined outside this chunk, so completion ownership is inferred but not proven locally.
- Module parameters and global transport template declarations are above this range. This chunk consumes them in probe/init/scan paths but does not show their declarations or validation.
- SCSI mid-layer and PCI core call ordering is external. The chunk assumes standard Linux driver lifecycle ordering for probe, scan, remove, shutdown, suspend/resume, and PCI error recovery callbacks.

