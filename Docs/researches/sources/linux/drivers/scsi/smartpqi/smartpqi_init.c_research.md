# Research: sources/linux/drivers/scsi/smartpqi/smartpqi_init.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e844ec44e610_0001: lines 1-9281
- chunk_0ee9d719a1c4_0002: lines 9282-11224

## Synthesized Findings

### chunk_e844ec44e610_0001 lines 1-9281

# Chunk Research: chunk_e844ec44e610_0001

Source path: `sources/linux/drivers/scsi/smartpqi/smartpqi_init.c`
Line range: 1-9281

## Scope

This chunk is the main body of the SmartPQI SCSI driver initialization file through the controller-offline/device-offline helpers. It covers module metadata and parameters, controller/device helper state, RAID-path and AIO-path request construction, device discovery and SCSI host integration, interrupt/event handling, queue/admin setup, firmware feature negotiation, controller initialization/resume support, PCI resource setup, controller resource teardown, OFA and controller-log host-memory helpers, and offline failure handling.

The chunk stops after `pqi_take_ctrl_devices_offline()`. The PCI probe/remove/shutdown, suspend/resume PM entry points, PCI ID table, module init/exit, and structure verification logic begin after this range.

## APIs and Entry Points

- Driver metadata and tunables:
  - Declares `DRIVER_VERSION` `2.1.36-026`, `DRIVER_NAME`, `DRIVER_NAME_SHORT`, module author/description/version/license, and module parameters for wildcard matching, heartbeat, controller shutdown on lockup, lockup action, logical-drive ordering, VSEP hiding, managed interrupts, and controller-ready timeout.
  - Global state includes `pqi_controller_count`, `pqi_lockup_action`, `pqi_supported_event_types`, `pqi_sas_transport_template`, and firmware-feature descriptors.

- SCSI midlayer entry points:
  - `pqi_driver_template` wires `pqi_scsi_queue_command()`, `pqi_scan_start()`, `pqi_scan_finished()`, `pqi_eh_device_reset_handler()`, `pqi_eh_abort_handler()`, `pqi_ioctl()`, `pqi_sdev_init()`, `pqi_sdev_configure()`, `pqi_sdev_destroy()`, and `pqi_map_queues()`.
  - `pqi_register_scsi()` allocates/configures a `Scsi_Host`, attaches SAS transport via `pqi_add_sas_host()`, and stores `ctrl_info` in host private data. `pqi_unregister_scsi()` reverses this.

- I/O submission APIs:
  - `pqi_raid_submit_scsi_cmd()` and `pqi_aio_submit_scsi_cmd()` are the normal SCSI command paths.
  - `pqi_raid_bypass_submit_scsi_cmd()` maps eligible logical-volume I/O directly to physical AIO requests, including RAID 1/triple mirror writes and RAID 5/6 parity-write IUs.
  - `pqi_submit_raid_request_synchronous()` is the central synchronous internal RAID-path submission helper for discovery, BMIC commands, event config, firmware-feature updates, CSMI SMP passthrough, host-memory updates, and ioctls.
  - `pqi_prep_for_scsi_done()` is exported within the compilation unit's broader driver interface and runs immediately before `scsi_done()`.

- Discovery and device lifecycle APIs:
  - `pqi_scan_scsi_devices()` serializes scans and invokes `pqi_update_scsi_devices()`.
  - `pqi_update_device_list()` reconciles newly reported physical/logical devices against `ctrl_info->scsi_device_list`, producing add/delete/update behavior.
  - `pqi_add_device()`, `pqi_remove_device()`, `pqi_sdev_init()`, `pqi_sdev_destroy()`, and SAS helpers outside this file manage OS-visible device objects.

- Controller lifecycle APIs:
  - `pqi_ctrl_init()` is the main bring-up path from SIS mode to PQI mode.
  - `pqi_ctrl_init_resume()` is the reduced reinitialization path used after OFA/reset resume, reusing previously allocated resources and queue structures.
  - `pqi_remove_ctrl()` performs shutdown-style teardown for a live `pqi_ctrl_info`.
  - `pqi_take_ctrl_offline()` marks firmware/controller failure, disables PCI, optionally sends SIS shutdown, and schedules `pqi_ctrl_offline_worker()`.

- User-visible sysfs/ioctl APIs:
  - Host attributes expose driver/firmware/model/serial/vendor, manual rescan, lockup action, stream detection, and RAID 5/6 write-bypass toggles.
  - Device attributes expose `lunid`, `unique_id`, `path_info`, `sas_address`, Smart Path enabled state, RAID level, RAID bypass count, NCQ priority enable, NUMA node, and write-stream count.
  - CCISS-compatible ioctls support rescan, PCI info, driver version, and passthrough (`CCISS_PASSTHRU`) with raw-I/O capability checks.

## Control Flow

- Initial controller bring-up:
  - `pqi_ctrl_init()` optionally handles kdump/reset-specific triage/logging waits, forces SIS mode, waits for SIS readiness, reads controller properties/capabilities/product ID, clamps outstanding request limits, calculates and allocates error/I/O resources, switches into PQI mode via `sis_init_base_struct_addr()`, creates admin queues, reports/validates device capability, sizes operational queues, enables MSI-X, allocates request/queue memory, creates operational queues, requests IRQs, enables PQI interrupts, marks the controller online, processes the config table, starts heartbeat, enables advanced RAID bypass features/events, registers SCSI/SAS host, configures controller logging host memory, reads product/serial info, enables diagnostic rescan, writes host wellness fields, schedules time updates, and kicks device scan.

- Resume/OFA reset:
  - `pqi_process_soft_reset()` handles OFA reset status from firmware. Driver-initiated or firmware-initiated reset drops PQI mode state, restarts through `pqi_ofa_ctrl_restart()` and `pqi_ctrl_init_resume()`, frees OFA memory, and unlocks OFA.
  - `pqi_ctrl_init_resume()` recreates admin/operational queues after re-entering PQI mode, unblocks requests, refreshes config/features/events/product details, handles controller-log memory depending on firmware support, and rescans devices.

- Device discovery:
  - `pqi_update_scsi_devices()` obtains physical and logical LUN reports, normalizes older physical LUN formats, optionally masks the VSEP, appends the controller to logical LUNs, allocates temporary `pqi_scsi_dev` entries, gathers physical/logical info, suppresses unsupported or erase-in-progress devices, assigns bus/target/lun, copies WWID/volume IDs, and calls `pqi_update_device_list()`.
  - `pqi_update_device_list()` marks existing devices gone, compares new entries by SCSI-3 address plus WWID/volume ID, updates unchanged devices, queues changed/missing devices for removal, queues new online devices for add, releases the spinlock, removes old OS devices, updates queue depth/rescans changed volumes, and exposes new devices to SCSI or SAS transport.

- Normal I/O:
  - `pqi_scsi_queue_command()` increments per-LUN outstanding counters, rejects offline/removed/reset/blocked devices, maps the blk-mq tag to a queue group, chooses logical RAID bypass when enabled and eligible, otherwise uses RAID path for logical devices or AIO/RAID path for physical devices.
  - Request builders allocate `pqi_io_request` slots from the SCSI tag for SML I/O or reserved slots for internal requests, populate request IDs/error indexes, map SG lists with optional chain descriptors, and enqueue through `pqi_start_io()`.
  - `pqi_start_io()` serializes per queue/path, appends an optional new request to the pending list, copies as many IUs as fit into the inbound queue, handles ring wrap, updates producer index, and leaves unsent requests queued for later interrupt-driven draining.

- Completion and interrupts:
  - `pqi_irq_handler()` validates INTx/MSI-X source, drains I/O completions with `pqi_process_io_intr()`, drains event completions on the event IRQ, increments interrupt count, and retries pending RAID/AIO queue submission.
  - `pqi_process_io_intr()` validates producer indexes, request IDs, and outstanding refcounts, decodes response IU types, attaches error-buffer entries when needed, calls RAID/AIO error translators, then calls each request completion callback.
  - SCSI completions unmap DMA, optionally request immediate retry for AIO path disabled or RAID-bypass retryable errors, free the request, and call `pqi_scsi_done()`.

- Error recovery:
  - RAID/AIO error translators map firmware data-in/out/service responses to SCSI status, host bytes, sense data, residuals, retries, and device-offline transitions.
  - `pqi_eh_device_reset_handler()` and `pqi_eh_abort_handler()` converge on `pqi_device_reset_handler()`. Reset blocks new requests, waits for quiesce, fails queued requests for the target LUN as reset/requeue, waits for inbound queues to drain, submits a TMF LUN reset with retries, and waits for pending I/O to finish.
  - Abort handling uses `scmd->host_scribble` as a completion handoff and schedules per-device/per-LUN `pqi_tmf_work` so reset processing happens outside the immediate EH callback.

- Events and heartbeat:
  - Event configuration assigns supported vendor event types to the event OQ. Event interrupts mark `ctrl_info->events[]` entries pending and schedule `pqi_event_worker()`.
  - Non-OFA events acknowledge immediately, trigger delayed rescans, mark logical volumes for rescan, or disable RAID bypass after AIO state changes.
  - OFA events allocate host memory, quiesce the controller and defer ack until after reset processing, or free OFA memory on cancel.
  - Heartbeat timer compares heartbeat counter and interrupt count. If neither advances, it takes the controller offline with `PQI_NO_HEARTBEAT`.

- Offline and teardown:
  - `pqi_take_ctrl_offline()` atomically moves the controller out of online/PQI mode, blocks requests, optionally asks firmware to shut down, disables PCI, logs the shutdown reason, and schedules deferred cleanup.
  - Deferred offline cleanup performs configured panic/reboot action, stops heartbeat, frees IRQs, cancels rescan/time work, waits for quiesce, completes/fails all outstanding requests, unblocks waiters, and marks devices offline.
  - `pqi_remove_ctrl()` handles ordinary removal: marks offline, stops timers/work, blocks requests, fails outstanding requests on surprise removal, unregisters SCSI/SAS, reverts to SIS mode if possible, and frees DMA/PCI/control resources.

## State and Data Model

- `struct pqi_ctrl_info` is the primary mutable controller state. This chunk initializes and mutates online/offline flags, PQI/SIS mode, PCI BAR mappings, register pointers, queue/admin memory, IRQ mode/vector counts, SCSI host, SAS host, scan/reset/OFA mutexes, request-block waitqueue, firmware feature flags, config-table pointers, heartbeat/soft-reset pointers, controller identity strings, host wellness/log/OFA buffers, and resource sizing fields.
- `struct pqi_scsi_dev` models a discovered logical/physical/SMP device. Important fields in this chunk include `scsi3addr`, WWID/volume ID, bus/target/lun, logical/physical flags, external RAID flag, AIO handle, RAID map, RAID bypass flags, RAID level, volume status, queue depth, NCQ priority flags, per-LUN outstanding counters, per-LUN reset flags, device removal/offline flags, SAS path metadata, stream tracking, and per-CPU RAID I/O stats.
- `struct pqi_io_request` is a per-slot request object with refcount ownership, request index, IU buffer, SG chain buffer, SCSI command pointer, status/error pointer, RAID-bypass bit, completion callback/context, queue group, and queue-list link.
- Queue state is split among admin queues, operational queue groups, and event queue. Producer/consumer index copies in host memory and MMIO registers drive ring submission/completion. Each queue group has separate RAID and AIO inbound queues, a shared outbound queue, submit locks, and pending request lists.
- Controller blocking uses `block_requests`, `num_busy_threads`, `num_blocked_threads`, `block_requests_wait`, `scan_mutex`, `lun_reset_mutex`, and `ofa_mutex` to coordinate scans, OFA, error recovery, internal commands, and normal I/O.
- Firmware feature state is negotiated through the PQI config table. Feature bits update controller booleans for RAID write bypass, soft-reset handshake, RAID/TMF timeouts, firmware triage, RPL extended format, multi-LUN support, and controller logging.
- Host-memory descriptors allocate firmware-usable DMA chunk lists for OFA and controller logging, then report them through vendor-general requests with signatures/versions.

## Dependencies

- Linux kernel subsystems: PCI, DMA mapping/coherent allocation, interrupt management, timers/workqueues, mutexes/spinlocks/semaphores/waitqueues, blk-mq, SCSI midlayer/error handling/ioctls/sysfs, SAS transport, reboot/panic, kdump, time/RTC BCD helpers, and user-copy/capability APIs.
- Driver-local headers and code:
  - `smartpqi.h` supplies PQI registers, IUs, queue structs, device/controller structs, constants, shutdown reasons, event/config-table layouts, RAID maps, and helper macros.
  - `smartpqi_sis.h` supplies SIS-mode operations such as controller-ready polling, firmware status, PQI capability reads, base-structure initialization, interrupt enabling, soft reset, shutdown, scratch register access, kdump triage/logging, and SIS reenable.
  - SAS helper functions such as `pqi_add_sas_host()`, `pqi_delete_sas_host()`, `pqi_add_sas_device()`, `pqi_remove_sas_device()`, and `pqi_find_device_by_sas_rphy()` are referenced but defined outside this chunk/file region.
  - `pqi_prep_for_scsi_done()` is used by the inline completion wrapper near the top and may be referenced from other SmartPQI translation units.
- Firmware/protocol dependencies: SIS controller handshake, PQI admin/general-management/vendor-general IUs, BMIC/CISS commands and VPD pages, REPORT PHYS/LOG formats, RAID map layout, OFA events, config-table sections, heartbeat/soft-reset table sections, and CCISS ioctl ABI compatibility.
- Hardware dependencies: BAR0 register layout, PQI register offset, INTx/MSI-X behavior, DMA addressability, queue element alignment, inbound spanning support, outbound non-spanning assumption, and firmware-provided queue/resource limits.

## Risks and Edge Cases

- Several state transitions depend on careful lock ordering across scan, LUN reset, OFA, SCSI block/unblock, request blocking, and heartbeat stop/start. A missed unblock can stall scans or I/O; an early unblock can allow commands during reset/OFA.
- `pqi_submit_raid_request_synchronous()` calls `pqi_wait_for_completion_io()` but does not assign its return value to `rc`; controller-offline timeout detection still influences `io_request` state through offline completion, but the local return path is subtle.
- `pqi_aio_submit_io()` maps `DMA_TO_DEVICE` to `SOP_READ_FLAG` and `DMA_FROM_DEVICE` to `SOP_WRITE_FLAG`; this may be intentional protocol direction naming from device perspective, but it is a high-risk area for maintainers because RAID-path code uses the visually opposite mapping.
- RAID-bypass math rejects many cases but still relies on firmware-provided RAID maps, feature bits, bounds such as `RAID_MAP_MAX_ENTRIES`, and validation performed at discovery time. Incorrect map sizes, row counts, parity offsets, or encryption limits can produce wrong physical I/O routing.
- Device-list reconciliation runs some updates under `scsi_device_list_lock` but intentionally defers SCSI/SAS add/remove work until after unlocking. Fields read by sysfs or I/O paths must remain valid across these transitions.
- `pqi_take_ctrl_devices_offline()` skips the last list entry because it continues when `list_is_last()` returns true. If intentional, it likely preserves the controller device; if not, it can leave one device online during controller-offline handling.
- Internal request allocation for non-SCSI commands spins over reserved slots without a sleep while waiting for a free slot. This is expected to be bounded by semaphore use, but reserved-slot exhaustion or missed completions could livelock a caller.
- Surprise removal/offline paths call request completion callbacks while iterating all request slots; callback behavior must not invalidate assumptions about subsequent slots or double-free request state.
- SCSI EH abort treats the operation as successful after scheduling/waiting for reset work and uses `host_scribble` compare/exchange to synchronize with normal completion. Misuse of `host_scribble` by future code would break this contract.
- Sysfs show paths take snapshots under `scsi_device_list_lock`, but counters and per-CPU stats can change concurrently; they are diagnostic rather than transactional.
- PCI initialization's error path after a failed completion-timeout update jumps to `release_regions` without unmapping `iomem_base`, so this region relies on later cleanup or may be a leak candidate if the function returns before `ctrl_info` teardown reaches it.

## Unresolved Cross-Chunk References

- Lines after 9281 define `pqi_print_ctrl_info()`, `pqi_pci_probe()`, `pqi_pci_remove()`, shutdown, module parameter processing, suspend/resume/freeze/thaw/poweroff handling, PCI ID table, module init/exit, and structure verification. Those are the external callers that make many lifecycle helpers in this chunk reachable.
- The exact probe error-unwind sequence is outside this chunk; validating resource cleanup for partial failures in `pqi_ctrl_init()` and `pqi_pci_init()` requires the next chunk.
- Power-management paths after this chunk likely call `pqi_ctrl_init_resume()`, `pqi_flush_cache()`, `pqi_remove_ctrl()`, and queue/offline helpers; complete suspend/resume semantics are not visible here.
- SAS transport helper implementations and some exported helper users are outside this range, so physical-device add/remove and rphy lookup behavior is only visible by call contract here.
- Structure definitions and many constants come from `smartpqi.h`; this chunk uses them extensively but does not contain their complete layouts.
- Module parameter normalization for `pqi_lockup_action_param` and `pqi_ctrl_ready_timeout_secs` occurs later, so this chunk only shows the storage and consumers.


### chunk_0ee9d719a1c4_0002 lines 9282-11224

# Chunk Research: chunk_0ee9d719a1c4_0002

Source path: `sources/linux/drivers/scsi/smartpqi/smartpqi_init.c`  
Line range: 9282-11224

## Scope And Role

This chunk is the tail of `smartpqi_init.c`. It begins with the closing brace of `pqi_take_ctrl_devices_offline()` from the previous chunk, then defines the PCI driver entry points, shutdown and power-management paths, module-parameter post-processing, the supported PCI device ID table, module init/exit registration, and `pqi_verify_structures()`.

The runtime role of this slice is driver lifecycle integration with the Linux PCI, SCSI, SAS transport, and PM subsystems. The compile-time role is ABI/layout enforcement for controller register blocks, request/response IUs, BMIC data structures, and queue sizing constants.

## APIs And Data

- `pqi_print_ctrl_info()` at lines 9284-9295 logs the controller description from `pci_device_id.driver_data`, falling back to `"Microchip Smart Family Controller"`.
- `pqi_pci_probe()` at lines 9297-9350 is the PCI probe callback. It prints controller info, optionally rejects wildcard-matched subsystem IDs, assigns a NUMA node if the device has none, allocates `struct pqi_ctrl_info`, stores `pci_dev`, runs PCI setup with `pqi_pci_init()`, and runs controller setup with `pqi_ctrl_init()`. On either setup failure it calls `pqi_remove_ctrl()`.
- `pqi_pci_remove()` at lines 9352-9376 is the PCI remove callback. It retrieves `ctrl_info`, distinguishes surprise removal by reading `PCI_SUBSYSTEM_VENDOR_ID` as `0xffff`, flushes cache only for graceful removal, and tears the controller down through `pqi_remove_ctrl()`.
- `pqi_crash_if_pending_command()` at lines 9378-9392 scans `ctrl_info->io_request_pool` up to `max_io_slots` and issues `WARN_ON()` for any request with a nonzero refcount. The pair of `WARN_ON(scmd != NULL)` and `WARN_ON(scmd == NULL)` intentionally warns for both SML I/O and driver-originated outstanding commands.
- `pqi_shutdown()` at lines 9394-9431 is the PCI shutdown callback. It waits for OFA completion, blocks SCSI requests, device reset, and controller requests, waits for quiescence, flushes controller cache with `RESTART` or `SHUTDOWN` depending on `system_state`, checks for pending commands, resets the controller, and unblocks device reset.
- `pqi_process_lockup_action_param()` at lines 9433-9450 maps the string module parameter `pqi_lockup_action_param` to `pqi_lockup_action` through `pqi_lockup_actions`.
- `pqi_process_ctrl_ready_timeout_param()` at lines 9452-9471 clamps `pqi_ctrl_ready_timeout_secs` into the supported 30 second to 30 minute range and propagates it to `sis_ctrl_ready_timeout_secs`.
- `pqi_process_module_params()` at lines 9473-9477 invokes both module-parameter processors during module init.
- Under `CONFIG_PM`, `pqi_get_flush_cache_shutdown_event()` at lines 9481-9487 special-cases subsystem device `0x1304` to use `RESTART`; other suspend/poweroff flushes use `SUSPEND`.
- Under `CONFIG_PM`, `pqi_suspend_or_freeze()` at lines 9489-9520 is shared by suspend and freeze. It quiesces the controller, optionally flushes cache for suspend, stops the heartbeat timer, checks for pending commands, frees IRQs, and clears `controller_online` and `pqi_mode_enabled`.
- `pqi_suspend()`, `pqi_resume_or_restore()`, `pqi_freeze()`, `pqi_thaw()`, and `pqi_poweroff()` at lines 9522-9592 provide PM callback bodies. Resume/restore requests IRQs, unblocks reset/request/scan paths, waits `PQI_POST_RESET_DELAY_SECS`, then calls `pqi_ctrl_init_resume()`. Thaw requests IRQs, marks the controller online and PQI mode enabled, and unblocks paths without reinitializing. Poweroff flushes cache and returns success.
- `pqi_pm_ops` at lines 9594-9601 wires suspend, resume, freeze, thaw, poweroff, and restore into the device PM core.
- `pqi_pci_id_table[]` at lines 9605-10676 lists supported SmartPQI controllers. Entries are mostly `PCI_DEVICE_SUB(PCI_VENDOR_ID_ADAPTEC2, 0x028f, subvendor, subdevice)` across many OEM and vendor subsystem IDs, followed by a wildcard subsystem entry and a zero terminator.
- `MODULE_DEVICE_TABLE(pci, pqi_pci_id_table)` at line 10678 exports the PCI modalias table.
- `pqi_pci_driver` at lines 10680-10691 binds the driver name, ID table, probe, remove, shutdown, and optional PM operations.
- `pqi_init()` at lines 10693-10712 is the module init function. It logs the driver name, runs `pqi_verify_structures()` and `sis_verify_structures()`, attaches the SAS transport with `sas_attach_transport(&pqi_sas_transport_functions)`, processes module params, and registers the PCI driver. If PCI registration fails, it releases the SAS transport.
- `pqi_cleanup()` at lines 10714-10718 unregisters the PCI driver and releases the SAS transport.
- `module_init(pqi_init)` and `module_exit(pqi_cleanup)` at lines 10720-10721 register module entry/exit points.
- `pqi_verify_structures()` at lines 10723-11224 is a compile-time assertion suite using `BUILD_BUG_ON()`, `offsetof()`, `sizeof()`, and `sizeof_field()` to verify controller register offsets, IU headers, AIO/RAID error info, device capability structures, admin request/response formats, RAID/AIO I/O requests, event structures, task-management structures, BMIC identify and sense-feature structures, queue element alignment/size limits, and reserved I/O slot limits.

## Control Flow

Probe control flow is linear with one cleanup path. `pqi_pci_probe()` rejects disabled wildcard matches before allocation, computes a usable NUMA node, allocates `ctrl_info`, then calls `pqi_pci_init()` followed by `pqi_ctrl_init()`. Any failure after allocation jumps to `error`, where `pqi_remove_ctrl()` is responsible for unwinding partially initialized state.

Remove control flow first determines whether the device is still config-space readable. A `0xffff` subsystem vendor ID is treated as surprise removal, which skips the cache flush. Any other value is graceful removal, so `pqi_flush_cache(ctrl_info, RESTART)` is attempted before `pqi_remove_ctrl()`.

Shutdown and suspend/freeze use the same high-level quiesce sequence: wait for OFA completion, block new external and internal activity, and wait until outstanding controller requests drain. Shutdown then flushes cache, checks pending commands, resets the controller, and unblocks device reset. Suspend/freeze stops interrupts and marks the controller offline/PQI mode disabled; suspend also flushes cache, while freeze does not.

Resume/restore and thaw diverge. Resume/restore requests IRQs, unblocks paths, waits a post-reset delay, then performs controller resume initialization. Thaw only restores IRQs, marks controller state online/PQI enabled, and unblocks paths, because freeze did not fully reset/reinitialize the controller in this chunk.

Module init performs compile-time-like runtime calls first (`pqi_verify_structures()`, `sis_verify_structures()`), attaches SAS transport before registering the PCI driver, and releases the SAS transport if PCI registration fails. Cleanup unregisters PCI first, then releases the transport, which prevents active PCI devices from referencing a released transport template.

`pqi_verify_structures()` has no runtime branching beyond compile-time assertion expansion. Its control-flow effect is build failure if any hardware-facing layout or queue invariant is wrong.

## State

- `struct pqi_ctrl_info` state mutated here includes `numa_node`, `pci_dev`, `ctrl_removal_state`, `controller_online`, and `pqi_mode_enabled`.
- `ctrl_info->io_request_pool`, `max_io_slots`, per-request `refcount`, and `scmd` are inspected during shutdown/suspend pending-command checks.
- Module parameters visible here include `pqi_disable_device_id_wildcards`, `pqi_lockup_action_param`, and `pqi_ctrl_ready_timeout_secs`.
- Global/module state updated here includes `pqi_lockup_action`, `sis_ctrl_ready_timeout_secs`, and `pqi_sas_transport_template`.
- PCI subsystem state is represented by `pqi_pci_id_table`, `pqi_pci_driver`, and per-device drvdata retrieved with `pci_get_drvdata()`.
- PM state is represented through `pqi_pm_ops` and controller flags toggled during suspend/freeze/thaw.
- Compile-time state consists of struct layouts and constants asserted by `pqi_verify_structures()`: PQI/SIS register maps, admin and operational queue element sizes, request/response IU ABI, BMIC wire formats, supported event table size, and reserved I/O slot limits.

## Dependencies

This chunk depends on Linux PCI APIs and types: `struct pci_dev`, `struct pci_device_id`, `struct pci_driver`, `PCI_DEVICE_SUB`, `PCI_ANY_ID`, `MODULE_DEVICE_TABLE`, `pci_get_drvdata()`, `pci_read_config_word()`, `pci_register_driver()`, `pci_unregister_driver()`, `PCI_SUBSYSTEM_VENDOR_ID`, and vendor ID macros.

It depends on Linux device/PM infrastructure: `struct device`, `dev_info()`, `dev_warn()`, `dev_err()`, `dev_to_node()`, `set_dev_node()`, `to_pci_dev()`, `struct dev_pm_ops`, `CONFIG_PM`, `system_state`, `SYSTEM_RESTART`, `ssleep()`, and `__maybe_unused`.

It depends on Linux NUMA, atomic, warning, and build-assert helpers: `NUMA_NO_NODE`, `cpu_to_node()`, `atomic_read()`, `WARN_ON()`, `BUILD_BUG_ON()`, `offsetof()`, `sizeof_field()`, and `ARRAY_SIZE()`.

It depends on SCSI/SAS transport state from other files: `struct scsi_cmnd`, `sas_attach_transport()`, `sas_release_transport()`, `pqi_sas_transport_functions`, and the global `pqi_sas_transport_template` consumed earlier when creating SCSI hosts.

Most driver-specific functions called here are defined earlier in this source file or related SmartPQI files: `pqi_alloc_ctrl_info()`, `pqi_pci_init()`, `pqi_ctrl_init()`, `pqi_remove_ctrl()`, `pqi_flush_cache()`, `pqi_wait_until_ofa_finished()`, request/reset/scan block and unblock helpers, `pqi_ctrl_wait_until_quiesced()`, `pqi_reset()`, `pqi_stop_heartbeat_timer()`, `pqi_free_irqs()`, `pqi_request_irqs()`, `pqi_ctrl_init_resume()`, and `sis_verify_structures()`.

The compile-time checks depend on all PQI and BMIC structure definitions and constants being visible before this chunk, including `struct pqi_ctrl_registers`, `struct pqi_iu_header`, `struct pqi_aio_error_info`, `struct pqi_raid_error_info`, `struct pqi_device_registers`, `struct pqi_general_admin_request`, `struct pqi_general_admin_response`, `struct pqi_raid_path_request`, `struct pqi_aio_path_request`, `struct pqi_io_response`, `struct pqi_general_management_request`, `struct pqi_device_capability`, event and task-management structures, BMIC identify/sense-feature structures, `PQI_OPERATIONAL_IQ_ELEMENT_LENGTH`, `PQI_OPERATIONAL_OQ_ELEMENT_LENGTH`, `PQI_QUEUE_ELEMENT_LENGTH_ALIGNMENT`, `PQI_NUM_SUPPORTED_EVENTS`, `pqi_supported_event_types`, `PQI_RESERVED_IO_SLOTS`, and maximum outstanding request constants.

## Risks And Edge Cases

- The chunk begins at line 9282 with only the closing brace of `pqi_take_ctrl_devices_offline()`. The body and behavior of that function are in the previous chunk.
- `pqi_pci_probe()` uses a broad wildcard subsystem entry unless `pqi_disable_device_id_wildcards` is set. This improves compatibility but can bind unsupported subsystem devices; the module parameter provides an escape hatch.
- The probe cleanup path delegates all partial-initialization unwinding to `pqi_remove_ctrl()`. That routine must tolerate states where `pqi_pci_init()` or `pqi_ctrl_init()` failed partway through.
- Surprise-removal detection relies on reading `PCI_SUBSYSTEM_VENDOR_ID` as `0xffff`. If config-space access fails differently, cache flushing and removal state classification may be wrong.
- Cache flush return values are logged but not propagated in remove, shutdown, suspend, and poweroff paths. These lifecycle callbacks continue teardown or power transition even after flush failure.
- `pqi_crash_if_pending_command()` deliberately fires a warning for any outstanding request, but it is invoked late in shutdown and suspend/freeze after quiescing. Any real warning here suggests a request leak, a quiesce bug, or unexpected controller/driver activity.
- Suspend/freeze callbacks assume `pci_get_drvdata()` returns a valid `ctrl_info`; unlike shutdown/remove, they do not null-check it.
- `pqi_suspend_or_freeze()` ignores the return value from `pqi_flush_cache()` during suspend. Power-management callers will see success even if cache flush failed.
- `pqi_poweroff()` also ignores `pqi_flush_cache()` failure and always returns success.
- `pqi_resume_or_restore()` unblocks request/reset/scan paths before `pqi_ctrl_init_resume()` succeeds. If resume initialization fails after unblocking, callers need to understand whether other parts of the driver re-block or recover.
- `pqi_thaw()` sets `controller_online` and `pqi_mode_enabled` before unblocking requests; it does not call the full resume initializer, so it relies on freeze preserving controller mode and queue state sufficiently.
- The PCI ID table includes a final `PCI_ANY_ID, PCI_ANY_ID` subsystem match. The wildcard warning in probe is therefore part of normal operation for IDs not explicitly listed.
- `pqi_get_flush_cache_shutdown_event()` hard-codes one subsystem device (`0x1304`) to use `RESTART` instead of `SUSPEND`; any similar hardware quirk must be added manually.
- `pqi_verify_structures()` is intentionally brittle. Any compiler packing change, structure edit, or protocol constant update that alters hardware ABI layout fails the build. That is desirable for hardware-facing structures, but it means refactors must update both structure definitions and these assertions together.
- `BUILD_BUG_ON(PQI_NUM_SUPPORTED_EVENTS != ARRAY_SIZE(pqi_supported_event_types))` couples a constant to a table defined elsewhere in the file. Adding/removing event types requires synchronized changes.

## Unresolved Cross-Chunk References

- The full body of `pqi_take_ctrl_devices_offline()` is immediately before this chunk; only its closing brace is present here.
- `pqi_lockup_actions`, `pqi_lockup_action`, `pqi_lockup_action_param`, `pqi_ctrl_ready_timeout_secs`, `pqi_disable_device_id_wildcards`, and module parameter declarations are defined earlier in `smartpqi_init.c`.
- `pqi_verify_structures()` is called before its definition in this chunk, so a forward declaration must exist earlier in the file.
- `pqi_sas_transport_template` is declared earlier in `smartpqi_init.c` and assigned in this chunk; it is also used earlier when creating SCSI hosts. `pqi_sas_transport_functions` is defined in `smartpqi_sas_transport.c`.
- `sis_ctrl_ready_timeout_secs` and `sis_verify_structures()` come from the SIS support code, not this chunk.
- The teardown, quiesce, reset, IRQ, and controller initialization helpers called by the lifecycle callbacks are outside this line range and determine most of the actual hardware behavior.
- The struct and constant definitions validated by `pqi_verify_structures()` are outside this chunk; this chunk only asserts their final layout and limits.

