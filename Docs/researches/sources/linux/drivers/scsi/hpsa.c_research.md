# Research: sources/linux/drivers/scsi/hpsa.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_09e4a8dafd58_0001: lines 1-9316
- chunk_7ab5c23d3539_0002: lines 9317-10006

## Synthesized Findings

### chunk_09e4a8dafd58_0001 lines 1-9316

# Chunk Research: chunk_09e4a8dafd58_0001

Source path: `sources/linux/drivers/scsi/hpsa.c`
Line range: 1-9316

## Scope

This chunk covers nearly all of the HP Smart Array `hpsa` SCSI driver before the tail of performant-mode allocation/free helpers and SAS transport callbacks. It includes module and PCI registration data, sysfs attributes, the SCSI host template, command allocation, synchronous internal command helpers, discovery and device-table reconciliation, normal and accelerated I/O submission, completion/error handling, passthrough ioctl handling, interrupt handlers, PCI/config-table setup, reset paths, controller monitoring workqueues, probe/remove/shutdown, and the beginning of performant-mode transition.

## APIs And Entry Points

- Module metadata and device matching:
  - `HPSA_DRIVER_VERSION`, `DRIVER_NAME`, `HPSA`, module author/description/version/license/alias.
  - Module parameter `hpsa_simple_mode` selects simple mode instead of performant mode.
  - `hpsa_pci_device_id[]` and `products[]` map PCI IDs/subsystem board IDs to product names and access-method tables.
  - `hpsa_pci_driver` registers `.probe = hpsa_init_one`, `.remove = hpsa_remove_one`, `.shutdown = hpsa_shutdown`, `.id_table`, and PM stubs.

- SCSI mid-layer integration:
  - `hpsa_driver_template` supplies `queuecommand`, scan callbacks, queue-depth callback, device reset EH, ioctl callbacks, `sdev_init`, `sdev_configure`, `sdev_destroy`, and device/host sysfs groups.
  - `hpsa_scsi_host_alloc()` allocates/configures `Scsi_Host`; `hpsa_scsi_add_host()` registers and scans it.
  - `hpsa_scsi_queue_command()` is the main data-path entry from SCSI.
  - `hpsa_scan_start()` serializes scans and calls `hpsa_update_scsi_devices()`.
  - `hpsa_scan_finished()` reports scan completion to SCSI.
  - `hpsa_change_queue_depth()` clamps queue depth to the driver device limit.
  - `hpsa_eh_device_reset_handler()` implements per-device reset error handling.
  - `hpsa_sdev_init()`, `hpsa_sdev_configure()`, and `hpsa_sdev_destroy()` bind/unbind `struct scsi_device` objects to `struct hpsa_scsi_dev_t`.

- Sysfs interfaces:
  - Per-device read-only attributes: `raid_level`, `lunid`, `unique_id`, `sas_address`, `hp_ssd_smart_path_enabled`, `path_info`.
  - Per-host attributes: `rescan`, `firmware_revision`, `commands_outstanding`, `transport_mode`, `resettable`, `hp_ssd_smart_path_status`, `raid_offload_debug`, `lockup_detected`, `ctlr_num`, `legacy_board`.
  - Writable host attributes validate permissions for Smart Path state and RAID offload debug with `CAP_SYS_ADMIN` and `CAP_SYS_RAWIO`; `rescan` schedules a SCSI scan.

- User ioctl surface:
  - `hpsa_ioctl()` handles selected `CCISS_*` ioctls, including scan-triggering legacy requests, PCI info, driver version, `CCISS_PASSTHRU`, and `CCISS_BIG_PASSTHRU`.
  - `hpsa_compat_ioctl()` translates 32-bit passthrough structures under `CONFIG_COMPAT`.
  - Passthrough concurrency is throttled by `h->passthru_cmds_avail`.

- PCI/controller lifecycle:
  - `hpsa_init_one()` is the probe path and orchestrates reset handling, PCI init, SCSI host allocation, DMA setup, IRQs, command/SG pools, performant mode, workqueues, SCSI registration, and controller monitoring.
  - `hpsa_remove_one()` tears down workqueues, SAS host, SCSI host, interrupts, controller memory, device state, command pools, config mappings, and controller info.
  - `hpsa_shutdown()` and `__hpsa_shutdown()` flush cache, turn interrupts off, free IRQs, and disable interrupt mode.

## Control Flow

- Probe sequence:
  - `hpsa_init_one()` looks up the board ID, optionally resets the controller for `reset_devices`, allocates `ctlr_info`, initializes locks/list state/per-cpu lockup state, and calls `hpsa_pci_init()`.
  - `hpsa_pci_init()` enables the PCI device, requests regions, enables bus mastering, chooses IRQ mode, maps controller memory, waits for firmware-ready scratchpad state, maps CISS config/transport tables, reads board limits, validates the CISS signature, sets support bits/quirks, and enters simple mode.
  - Probe then allocates `Scsi_Host`, sets DMA mask, disables interrupts, requests IRQs, allocates command and SG-chain pools, initializes waitqueues/mutexes, sets `pci_set_drvdata`, and enters performant mode through `hpsa_put_ctlr_into_performant_mode()`.
  - Workqueues are created after performant mode. If a kdump hard reset was unsupported, the driver performs a soft reset with discard-completion IRQ handlers, then frees all prior allocations and restarts initialization.
  - After successful setup, interrupts are enabled, HBA inquiry data is cached, last logical LUN data is allocated if possible, `scsi_add_host()`/`scsi_scan_host()` are invoked, and delayed monitor/rescan/event work starts.

- Device discovery:
  - `hpsa_update_scsi_devices()` allocates temporary report-LUN and device arrays, clears pending rescan state, gathers physical and logical LUN lists, reads local logical count, detects external controllers, allocates candidate device structs, and determines controller LUN position based on SCSI revision.
  - For each physical/logical/controller slot, it selects LUN address bytes, determines external status, skips masked spare/non-disk devices where appropriate, issues inquiry/VPD/BMIC commands via `hpsa_update_device_info()`, assigns bus/target/lun, marks physical/exposed state, gets SAS/path/ioaccel/enclosure information, and appends eligible devices.
  - If SAS host state is absent, `hpsa_add_sas_host()` is called (defined after this chunk).
  - `adjust_hpsa_scsi_table()` compares the candidate list against `h->dev[]`, removes missing devices, replaces changed devices, updates minor attribute changes, adds new devices, rebuilds logical-volume physical-disk pointers for offload, enables deferred offload, and notifies the SCSI/SAS layers outside `devlock`.

- Normal I/O path:
  - `hpsa_scsi_queue_command()` rejects commands for missing/removed devices and locked controllers, allocates a tagged command from the request tag, zeroes `cmd->result`, optionally attempts accelerated I/O, and otherwise calls `hpsa_ciss_submit()`.
  - `hpsa_ciss_submit()` fills the CISS command header, LUN, tag, CDB, transfer direction, SG list through `hpsa_scatter_gather()`, checks reset state, links the command to the device, and submits it with `enqueue_cmd_and_start_io()`.
  - `__enqueue_cmd_and_start_io()` adjusts lockup detection for firmware flash commands, increments controller and per-device outstanding counts, selects the CPU reply queue from `h->reply_map`, encodes performant/ioaccel bus-address bits, and writes to the appropriate submission register or access method.

- Accelerated I/O path:
  - `hpsa_ioaccel_submit()` tries RAID offload for logical volumes with `offload_enabled`, or HBA direct accel for physical devices with `hba_ioaccel_enabled`; driver-initiated retries set `retry_pending`.
  - `hpsa_scsi_ioaccel_raid_map()` accepts read/write CDBs, rejects unsupported opcodes, invalid ranges, multi-row/multi-column requests, and writes to non-RAID0. It maps logical LBAs to physical disk handles for RAID0/1/ADM/5/6, handles mirror load balancing, builds a physical READ/WRITE(10/16), and queues through the ioaccel path.
  - `hpsa_scsi_ioaccel_direct_map()` routes HBA disk I/O directly to the device handle.
  - `hpsa_scsi_ioaccel_queue_command()` enforces physical-device queue depth using `ioaccel_cmds_out`, then calls mode 1 or mode 2 submission.
  - Mode 1 submission fills `struct io_accel1_cmd` with SG entries, CISS LUN, CDB, transfer length, control flags, and ioaccel handle.
  - Mode 2 submission fills `struct io_accel2_cmd`, handles SG chaining, encryption metadata, error-data pointer, nexus/tag, and DMA mapping of chain blocks.
  - `hpsa_command_resubmit_worker()` handles accel retry fallback, optionally retrying ioaccel2 set-full cases, then resubmitting down the normal CISS path if needed.

- Completion path:
  - `do_hpsa_intr_intx()` and `do_hpsa_intr_msi()` retrieve raw completion tags, update `last_intr_timestamp`, and call `process_indexed_cmd()`.
  - `process_indexed_cmd()` derives the command index from the direct lookup tag and calls `finish_cmd()`.
  - `finish_cmd()` restores normal lockup sampling after firmware flash commands, then dispatches to `complete_scsi_command()` for SCSI/ioaccel commands or completes a wait object for ioctl/internal/TMF commands.
  - `complete_scsi_command()` unmaps DMA/SG chains, handles removed devices and controller lockup, decodes ioaccel2 completions, copies sense/residual status, translates CISS command statuses to SCSI results, marks devices removed on selected errors, may request rescans, and frees/dones the command.

- Internal synchronous commands:
  - `cmd_alloc()` reserves one of the low-numbered driver command slots and never returns NULL; `cmd_free()` releases by refcount and bitmap.
  - `hpsa_scsi_do_simple_cmd()` submits an internal command and waits for completion unless lockup is already detected.
  - `hpsa_scsi_do_simple_cmd_with_retry()` retries on unit attention and busy/task-set-full with bounded backoff, then unmaps one SG.
  - `fill_cmd()` builds common inquiry, report LUN, BMIC, cache flush, TUR, RAID map, and reset CDBs and maps a single buffer if present.

- Reset and readiness:
  - `hpsa_eh_device_reset_handler()` serializes reset with `reset_lock` and `reset_mutex`, blocks new commands via `dev->in_reset`, waits briefly for outstanding commands, sends logical or physical resets, waits for outstanding count to drain, and waits for TUR readiness.
  - Kdump hard reset uses board resetability tables, config-table driver version stamping, PCI power-state or doorbell reset, board-ready polling, and driver-version comparison to confirm reset.
  - Kdump soft reset sends a host reset command, waits for board not-ready then ready, and relies on temporary IRQ handlers that discard stale completions.

- Monitoring and rescans:
  - `hpsa_monitor_ctlr_worker()` periodically samples heartbeat unless recent interrupts indicate activity; unchanged heartbeat triggers `controller_lockup_detected()`.
  - `controller_lockup_detected()` disables controller interrupts, stores lockup state in per-cpu memory, may request controller checkpoint, disables PCI, and fails outstanding commands.
  - `hpsa_event_monitor_worker()` checks firmware event bits, acknowledges events, blocks requests for ioaccel state/config changes, turns off affected offload, drains accel commands, and rescans.
  - `hpsa_rescan_ctlr_worker()` performs driver-requested rescans, scans when offline devices become ready, and optionally polls logical LUN changes when external controllers force discovery polling.

- Performant-mode setup through line 9316:
  - `calc_bucket_map()` maps SG counts to block-fetch-table bucket indices.
  - `hpsa_enter_performant_mode()` chooses transport flags and access methods, zeros reply queues, writes block-fetch tables and reply queue table entries, requests performant mode through the config-table doorbell, validates `TransportActive`, and initializes ioaccel1 request/reply metadata when supported.
  - The chunk ends in the ioaccel2 setup branch immediately after reading `io_accel_request_size_offset` and starting a `BUILD_BUG_ON(offsetof(struct CfgTable, ...` assertion; the remainder is outside this chunk.

## State And Data Structures

- Global/static state:
  - `hpsa_simple_mode` controls transport choice.
  - `number_of_controllers` assigns controller numbers.
  - `hpsa_sas_transport_template` is used by SCSI host setup and SAS helper calls outside this chunk.
  - `SCSI_CMD_BUSY` and `SCSI_CMD_IDLE` are sentinel `struct scsi_cmnd *` values used for command state.

- Controller state in `struct ctlr_info`:
  - PCI/config: `pdev`, `board_id`, `product_name`, `legacy_board`, `paddr`, `vaddr`, `cfgtable`, `transtable`, `access`, `transMethod`, `fw_support`, `TMFSupportFlags`.
  - Command resources: `nr_cmds`, `max_commands`, `cmd_pool`, `errinfo_pool`, DMA handles, `cmd_pool_bits`, SG-chain arrays, ioaccel command pools and block fetch tables.
  - SCSI/discovery: `scsi_host`, `dev[]`, `ndevices`, `sas_host`, `hba_inquiry_data`, `lastlogicals`, `discovery_polling`, `offline_device_list`.
  - IRQ/reply: `msix_vectors`, `intr_mode`, `q[]`, `intrname[]`, `reply_queue[]`, `reply_queue_size`, `nreply_queues`, `reply_map`, `commands_outstanding`.
  - Concurrency: `lock`, `devlock`, `scan_lock`, `reset_lock`, `offline_device_lock`, `reset_mutex`, waitqueues, `scan_finished`, `scan_waiting`, `reset_in_progress`, `remove_in_progress`.
  - Health/event: per-cpu `lockup_detected`, heartbeat timestamps/counters, `events`, delayed work items/workqueues, firmware flash counter and heartbeat interval.
  - Policy/debug: `acciopath_status`, `raid_offload_debug`, `passthru_cmds_avail`, `drv_req_rescan`.

- Device state in `struct hpsa_scsi_dev_t`:
  - Identity/location: `scsi3addr`, `device_id`, `vendor`, `model`, `rev`, `devtype`, `bus`, `target`, `lun`, `physical_device`, `external`, `expose_device`, SAS/path/enclosure fields.
  - Runtime flags: `removed`, `was_removed`, `in_reset`, `volume_offline`.
  - Queue/offload: `queue_depth`, `ioaccel_handle`, `hba_ioaccel_enabled`, `offload_config`, `offload_enabled`, `offload_to_be_enabled`, `offload_to_mirror`, `ioaccel_cmds_out`, `commands_outstanding`.
  - RAID offload: `raid_level`, `raid_map`, `nphysical_disks`, `phys_disk[]`.

- Command state:
  - `struct CommandList` instances are indexed either by reserved internal bitmap slots or by block request tag plus `HPSA_NRESERVED_CMDS`.
  - Fields such as `cmd_type`, `scsi_cmd`, `device`, `phys_disk`, `retry_pending`, `waiting`, `busaddr`, `Header`, `Request`, `SG`, and `err_info` drive submission and completion.
  - `cmd_type` distinguishes normal SCSI, ioaccel1, ioaccel2, ioctl/internal pending commands, and ioaccel2 TMF.

## Dependencies

- Kernel subsystems:
  - PCI (`pci_enable_device`, BAR/resource APIs, MSI/MSI-X allocation, DMA masks, PCI PM reset).
  - SCSI core and block layer (`Scsi_Host`, `scsi_cmnd`, request tags, scan/remove/add, queue depth, error handling, sense parsing).
  - SAS transport (`sas_rphy`, SAS host/device helper prototypes and later definitions).
  - DMA mapping/coherent allocation, scatterlist handling, workqueues, timers/jiffies, waitqueues, completions, spinlocks/mutexes/atomics/per-cpu data, sysfs attributes, user-copy APIs, capabilities.

- Local headers:
  - `hpsa_cmd.h` and `hpsa.h` define controller structures, CISS command layouts, BMIC/VPD constants, transport flags, register offsets, access-method tables (`SA5_access`, `SA5_performant_access`, `SA5_ioaccel_mode*`), RAID map formats, device limits, and helper macros such as `kmalloc_obj`, `kzalloc_obj`, `MASKED_DEVICE`, `GET_BMIC_DRIVE_NUMBER`, and `TYPE_ATTR_DIR`.

- Hardware/firmware contracts:
  - CISS config table signature and fields, transport mode doorbell protocol, reply queues, block fetch table encoding, ioaccel1/ioaccel2 command formats, BMIC commands, VPD pages, report LUN formats, heartbeat/scratchpad registers, and controller event notification bits.

## Risks And Edge Cases

- Command allocation:
  - `cmd_alloc()` intentionally spins forever until a reserved command slot is free. Starvation is documented as theoretically possible, and a missing completion/free could hang internal command users.
  - Tagged command allocation assumes the block layer provides unique valid tags; collisions are warned and result in device busy, while out-of-range tags trigger `BUG()`.

- Locking/concurrency:
  - Device table updates are guarded by `devlock`, but some command matching paths note FIXME comments around checking `dev->phys_disk[]` without an obvious lock.
  - `hpsa_cmd_resolve_events()` relies on memory barriers so reset waiters see idle commands and updated outstanding counts.
  - Reset, scan, event-monitor, rescan, and removal paths share flags (`reset_in_progress`, `drv_req_rescan`, `remove_in_progress`) and must avoid starting scans or work after teardown.
  - `hpsa_scsi_ioaccel_raid_map()` toggles mirror-selection state (`offload_to_mirror`) with comments acknowledging concurrent callers can race; local copies are used in ADM logic, but load-balancing state remains shared.

- DMA/SG handling:
  - SG count assumptions are enforced with `BUG_ON(scsi_sg_count(cmd) > h->maxsgentries)`.
  - Chained SG blocks require preallocation and explicit DMA map/unmap paths; incorrect chain size or missed unmap would leak mappings.
  - Several accelerated paths decrement `ioaccel_cmds_out` on early failure, while completion decrements for issued commands; mismatched early-return accounting is a key audit area.

- Firmware quirks and controller state:
  - Lockup detection is heartbeat-based and is relaxed during firmware flash because heartbeat updates may stall.
  - Some controllers emit bogus interrupts after reset with interrupts disabled; discard handlers guard this only in reset-device scenarios.
  - Multiple legacy/old-board paths handle unsupported extended report LUN, reset, MSI, SG chaining, and volume status behavior.
  - Doorbell mode-change and event-clear waits can take long bounded intervals; removal can short-circuit mode-change waits.

- Discovery correctness:
  - Device identity is primarily `scsi3addr` plus inquiry data/device ID. A same-address changed identity replaces devices unless the new candidate is offline, in which case it is kept offline.
  - Offline volumes are not exposed to the SCSI layer and are monitored for readiness later.
  - Skipping spares avoids spinning them up but depends on BMIC identify data and report-LUN flags.
  - External controller detection disables report-LUN caching and enables polling, increasing reliance on periodic internal commands.

- Error handling:
  - `complete_scsi_command()` maps many controller statuses to SCSI host/result values; some firmware bug cases intentionally translate invalid/zero status to no-connect.
  - For ioaccel logical volumes, most accel errors fall back to normal RAID path; ioaccel disabled turns off offload.
  - Controller lockup completion path sets `CMD_CTLR_LOCKUP` and fails outstanding commands, but paths in progress must tolerate PCI disabled and forced completions.

- Passthrough ioctls:
  - Require `CAP_SYS_RAWIO` and have concurrency limits, but user-controlled CDB/request fields are sent to hardware. Buffer sizes are checked for direction and kmalloc/SG limits.
  - Big passthrough splits user buffers across SG entries and must unwind partial allocations/mappings carefully.

- Reset paths:
  - Hard reset validation writes the driver version into the config table and compares after reset; if stale, it falls back to soft reset.
  - Soft reset after partial initialization deliberately discards completions for 10 seconds, then tears down and reinitializes everything.
  - `hpsa_send_host_reset()` intentionally does not wait or free the command because reset may not complete and initialization follows.

## Unresolved Cross-Chunk References

- The chunk ends inside `hpsa_enter_performant_mode()` before the ioaccel2 block-fetch-table/config-table write logic completes. The final return paths and any additional initialization are in lines after 9316.
- `hpsa_put_ctlr_into_performant_mode()`, `hpsa_free_performant_mode()`, ioaccel command/BFT allocation/free helpers, and `hpsa_drain_accel_commands()` are declared/used here but defined after this chunk.
- SAS transport helpers are declared and called here (`hpsa_add_sas_host`, `hpsa_delete_sas_host`, `hpsa_add_sas_device`, `hpsa_remove_sas_device`, `hpsa_find_device_by_sas_rphy`) but their implementations are after this chunk.
- Module init/exit functions (`hpsa_init`, `hpsa_cleanup`) and SAS function-template callbacks are outside this chunk, so registration of `hpsa_pci_driver` and SAS transport template allocation/release are not fully visible here.
- Access method structures and many constants/macros are defined in local headers or other source sections, not in this chunk; this report infers their roles from usage.
- The exact layout assertion begun at line 9316 is incomplete in this chunk, so ioaccel2 performant-mode setup details must be reconciled with the following chunk.


### chunk_7ab5c23d3539_0002 lines 9317-10006

# Chunk Research: chunk_7ab5c23d3539_0002

Source path: `sources/linux/drivers/scsi/hpsa.c`
Line range: 9317-10006

## Scope

This chunk is the closing portion of the `hpsa.c` source file. It starts in the tail of `hpsa_enter_performant_mode()`'s ioaccel2 block-fetch-table setup, then defines allocator/free helpers for ioaccel command pools, performant-mode setup and teardown, ioaccel command draining, SAS transport object management, the driver's SAS transport callback table, module init/exit registration, and compile-time layout checks for controller command/data structures.

The chunk owns two major runtime areas:

- Controller performant/ioaccel mode resource management for reply queues, block fetch tables, and ioaccel command pools.
- SAS transport integration for exposing the HPSA controller and its discovered devices through Linux SAS transport objects.

The range also contains the final module entry points and `module_init()`/`module_exit()` declarations.

## APIs And Data Defined

- `hpsa_free_ioaccel1_cmd_and_bft(struct ctlr_info *h)` releases the ioaccel1 coherent command pool and ioaccel1 block fetch table, then nulls `h->ioaccel_cmd_pool`, `h->ioaccel_cmd_pool_dhandle`, and `h->ioaccel1_blockFetchTable`.
- `hpsa_alloc_ioaccel1_cmd_and_bft(struct ctlr_info *h)` reads `h->cfgtable->io_accel_max_embedded_sg_count`, clamps it to `IOACCEL1_MAXSGENTRIES`, checks `struct io_accel1_cmd` alignment with `BUILD_BUG_ON`, allocates `h->ioaccel_cmd_pool` with `dma_alloc_coherent()`, allocates `h->ioaccel1_blockFetchTable` with `kmalloc()`, zeroes the command pool, and returns `0` or `-ENOMEM`.
- `hpsa_free_ioaccel2_cmd_and_bft(struct ctlr_info *h)` releases ioaccel2 SG chain blocks through `hpsa_free_ioaccel2_sg_chain_blocks()`, releases `h->ioaccel2_cmd_pool`, and frees `h->ioaccel2_blockFetchTable`.
- `hpsa_alloc_ioaccel2_cmd_and_bft(struct ctlr_info *h)` mirrors the ioaccel1 allocation path for `struct io_accel2_cmd`, clamps to `IOACCEL2_MAXSGENTRIES`, allocates ioaccel2 SG chain blocks with `hpsa_allocate_ioaccel2_sg_chain_blocks()`, and cleans up on any failure.
- `hpsa_free_performant_mode(struct ctlr_info *h)` is the aggregate teardown for allocations made by `hpsa_put_ctlr_into_performant_mode()`: `h->blockFetchTable`, reply queues, ioaccel1 resources, and ioaccel2 resources.
- `hpsa_put_ctlr_into_performant_mode(struct ctlr_info *h)` is the main performant-mode setup entry point. It checks `hpsa_simple_mode`, reads `TransportSupport`, conditionally allocates ioaccel resources, allocates one DMA reply queue per MSI-X vector or one queue without MSI-X, allocates the standard `blockFetchTable`, and calls `hpsa_enter_performant_mode()`.
- `is_accelerated_cmd(struct CommandList *c)` identifies `CMD_IOACCEL1` and `CMD_IOACCEL2`.
- `hpsa_drain_accel_commands(struct ctlr_info *h)` scans every `CommandList` in `h->cmd_pool`, temporarily increments the command refcount, counts allocated accelerated commands, frees the temporary reference with `cmd_free()`, and sleeps until no accelerated command remains allocated.
- SAS object helpers are defined for allocation, registration, lookup, and teardown: `hpsa_alloc_sas_phy()`, `hpsa_free_sas_phy()`, `hpsa_sas_port_add_phy()`, `hpsa_sas_port_add_rphy()`, `hpsa_alloc_sas_port()`, `hpsa_free_sas_port()`, `hpsa_alloc_sas_node()`, `hpsa_free_sas_node()`, and `hpsa_find_device_by_sas_rphy()`.
- Controller/device SAS entry points are defined: `hpsa_add_sas_host()`, `hpsa_delete_sas_host()`, `hpsa_add_sas_device()`, and `hpsa_remove_sas_device()`.
- SAS transport callbacks are defined: `hpsa_sas_get_linkerrors()`, `hpsa_sas_get_enclosure_identifier()`, `hpsa_sas_get_bay_identifier()`, `hpsa_sas_phy_reset()`, `hpsa_sas_phy_enable()`, `hpsa_sas_phy_setup()`, `hpsa_sas_phy_release()`, and `hpsa_sas_phy_speed()`.
- `hpsa_sas_transport_functions` binds those callbacks into a `struct sas_function_template`.
- `hpsa_init()` attaches the SAS transport template with `sas_attach_transport()` and registers the PCI driver with `pci_register_driver()`.
- `hpsa_cleanup()` unregisters the PCI driver and releases the SAS transport template.
- `verify_offsets()` uses `BUILD_BUG_ON(offsetof(...))` checks to pin ABI/hardware layout offsets for `struct raid_map_data`, `struct io_accel2_cmd`, and `struct io_accel1_cmd`.

## Control Flow

The performant-mode setup flow is:

1. `hpsa_put_ctlr_into_performant_mode()` returns immediately in module `hpsa_simple_mode` or when `TransportSupport` does not advertise `PERFORMANT_MODE`.
2. If ioaccel1 is supported, it allocates the ioaccel1 command pool and block fetch table. Otherwise, if ioaccel2 is supported, it allocates the ioaccel2 command pool, block fetch table, and optional ioaccel2 SG chain blocks.
3. It sets `h->nreply_queues` from `h->msix_vectors` or falls back to one queue, refreshes `h->max_commands`, derives `h->reply_queue_size`, and allocates DMA reply queue buffers.
4. It allocates the standard performant-mode `h->blockFetchTable`.
5. It calls `hpsa_enter_performant_mode()`, whose tail in this chunk maps and programs ioaccel2 BFT2 registers when ioaccel2 is active, rings `SA5_DOORBELL`, waits for `hpsa_wait_for_mode_change_ack()`, and returns `0` or `-ENODEV`.
6. Any failure unwinds through `clean2`/`clean1`, freeing the standard block fetch table, reply queues, and both ioaccel resource sets.

The ioaccel drain flow is a polling loop used after accelerator path state/configuration changes. Each pass walks `h->nr_cmds`, obtains a temporary reference with `atomic_inc_return(&c->refcount)`, treats `refcount > 1` as "command allocated", counts the allocated commands whose `cmd_type` is ioaccel1/ioaccel2, drops the temporary reference through `cmd_free()`, and sleeps for 100 ms if any accelerated commands are still outstanding.

The SAS host setup flow is:

1. `hpsa_add_sas_host()` allocates an `hpsa_sas_node` parented by `h->scsi_host->shost_dev`.
2. It allocates a SAS port for `h->sas_address`.
3. It allocates one SAS phy with the port's next phy index.
4. It initializes and registers the phy with `hpsa_sas_port_add_phy()`.
5. On success, it stores the node in `h->sas_host`; on failure, it unwinds the partially created SAS objects.

The SAS device setup flow allocates a SAS port for `device->sas_address`, allocates an end-device rphy with `sas_end_device_alloc()`, stores cross-links in `hpsa_sas_port->rphy` and `device->sas_port`, initializes the rphy identify data, and calls `sas_rphy_add()`. Removal frees the saved SAS port and clears `device->sas_port`.

Module lifecycle is straightforward: init attaches SAS transport first, then registers the PCI driver; if PCI registration fails, SAS transport is released. Exit unregisters PCI first, then releases SAS transport.

## State And Data Effects

- `h->ioaccel_maxsg` is overwritten from firmware config table data and clamped by the selected ioaccel mode.
- `h->ioaccel_cmd_pool`, `h->ioaccel_cmd_pool_dhandle`, `h->ioaccel1_blockFetchTable`, `h->ioaccel2_cmd_pool`, `h->ioaccel2_cmd_pool_dhandle`, and `h->ioaccel2_blockFetchTable` are allocated and freed here.
- `hpsa_free_ioaccel2_cmd_and_bft()` also affects `h->ioaccel2_cmd_sg_list` through the external SG-chain free helper.
- `h->nreply_queues`, `h->reply_queue_size`, and each `h->reply_queue[i]` buffer's `head`, `busaddr`, `size`, `wraparound`, and `current_entry` are initialized for performant mode.
- `h->blockFetchTable` is allocated here and consumed by `hpsa_enter_performant_mode()` to program controller block-fetch registers.
- The tail of `hpsa_enter_performant_mode()` in this chunk sets `h->ioaccel2_bft2_regs` from a remapped PCI MMIO region and writes BFT2 values to that region.
- SAS setup mutates list heads and list entries in `hpsa_sas_node`, `hpsa_sas_port`, and `hpsa_sas_phy`; stores `h->sas_host`; sets `device->sas_port`; and sets `hpsa_sas_phy->added_to_port` once the phy is on the port list.
- SAS identify data is populated with SAS address, device type, STP initiator/target protocol bits, and unknown link rates.
- `hpsa_sas_get_enclosure_identifier()` returns `sd->eli` through the caller's `identifier` pointer after resolving the `sas_rphy` back to an HPSA device.
- `hpsa_sas_transport_template` is globally assigned by `hpsa_init()` and released in both the init failure path and module cleanup.

## Dependencies

- Firmware/config-table MMIO fields: `h->cfgtable->TransportSupport`, `io_accel_max_embedded_sg_count`, `io_accel_request_size_offset`, and performant-mode fields programmed by the preceding part of `hpsa_enter_performant_mode()`.
- PCI/MMIO helpers and constants: `readl()`, `writel()`, `remap_pci_mem()`, `pci_resource_start()`, `SA5_DOORBELL`, `CFGTBL_ChangeReq`, `PERFORMANT_MODE`, `CFGTBL_Trans_io_accel1`, `CFGTBL_Trans_io_accel2`, and related transport flags.
- DMA/memory allocation APIs: `dma_alloc_coherent()`, `dma_free_coherent()`, `kmalloc()`, `kfree()`, and local `kzalloc_obj()` allocation macros.
- External HPSA helpers defined outside this chunk: `hpsa_free_ioaccel2_sg_chain_blocks()`, `hpsa_allocate_ioaccel2_sg_chain_blocks()`, `hpsa_get_max_perf_mode_cmds()`, `hpsa_free_reply_queues()`, `hpsa_enter_performant_mode()`'s earlier body, `hpsa_wait_for_mode_change_ack()`, `hpsa_find_cfg_addrs()`, `calc_bucket_map()`, `cmd_free()`, `shost_to_hba()`, and `phy_to_shost()`.
- Command/data structures and fields from headers or earlier source: `struct ctlr_info`, `struct CommandList`, `struct hpsa_scsi_dev_t`, `struct hpsa_sas_node`, `struct hpsa_sas_port`, `struct hpsa_sas_phy`, `struct io_accel1_cmd`, `struct io_accel2_cmd`, and `struct raid_map_data`.
- Linux SAS transport APIs: `sas_attach_transport()`, `sas_release_transport()`, `sas_phy_alloc()`, `sas_phy_add()`, `sas_phy_free()`, `sas_phy_delete()`, `sas_port_alloc_num()`, `sas_port_add()`, `sas_port_add_phy()`, `sas_port_delete_phy()`, `sas_port_delete()`, `sas_port_free()`, `sas_end_device_alloc()`, `sas_rphy_add()`, and `sas_rphy_free()`.
- Linux driver registration APIs: `pci_register_driver()`, `pci_unregister_driver()`, `module_init()`, and `module_exit()`.
- Callers outside this chunk include PCI init/shutdown paths for `hpsa_put_ctlr_into_performant_mode()` and `hpsa_free_performant_mode()`, event handling for `hpsa_drain_accel_commands()`, SCSI/device table adjustment for SAS device add/remove, and controller removal for SAS host deletion.

## Risks And Invariants

- Ioaccel command structures must remain aligned to their hardware-required command-list alignment. The `BUILD_BUG_ON(sizeof(...) % IOACCEL*_COMMANDLIST_ALIGNMENT)` checks prevent layout drift that would corrupt hardware address/tag interpretation.
- Allocation unwind depends on the free helpers being idempotent for partially initialized state. The helpers explicitly null most freed pointers, which protects repeated teardown paths.
- `hpsa_put_ctlr_into_performant_mode()` allocates ioaccel resources before reply queues. Any new failure path added between those stages must continue to release both ioaccel mode variants safely.
- `hpsa_free_performant_mode()` does not unmap `h->ioaccel2_bft2_regs` in this chunk. Whether that mapping is intentionally persistent or freed elsewhere is unresolved from this slice.
- The ioaccel1/ioaccel2 selection is `if ... else if`, so a controller advertising both flags takes the ioaccel1 allocation path in this function. That matches the local control flow but should be kept consistent with the earlier `hpsa_enter_performant_mode()` access-method selection.
- `hpsa_drain_accel_commands()` relies on `atomic_inc_return()` plus `cmd_free()` as a safe transient reference protocol over every command slot. If the refcount semantics change outside this chunk, this polling loop could either miss active commands or free a reference incorrectly.
- The drain loop has no timeout. If an accelerated command never drains, the caller can sleep indefinitely in 100 ms intervals.
- SAS free ordering is significant: phys are detached/deleted before their port is deleted, and rphys must be freed through the libsas lifetime API on setup failure.
- `hpsa_free_sas_phy()` unconditionally calls `sas_port_delete_phy()` before checking `added_to_port`; this assumes a phy passed to that helper reached a state where libsas tolerates deletion from the port.
- `hpsa_add_sas_device()` assigns `device->sas_port` before `sas_rphy_add()` succeeds, then clears it on failure. Any future failure path between assignment and cleanup must preserve that invariant.
- `hpsa_find_device_by_sas_rphy()` scans `h->dev[]` without taking `h->devlock` in this chunk. Safety depends on SAS transport callback context and surrounding device-table lifetime rules outside this slice.
- The SAS callbacks are mostly stubs. Link errors, bay identifier, reset, enable, setup, release, and speed programming do not perform hardware operations; user-visible SAS transport behavior is intentionally limited here.
- `verify_offsets()` is marked unused but still compiled; its `BUILD_BUG_ON` checks are compile-time hardware ABI guards for packed structures. Any struct reordering or padding change that violates these offsets must be treated as a hardware contract break, not cosmetic churn.

## Unresolved Cross-Chunk References

- Lines before 9317 contain most of `hpsa_enter_performant_mode()`, including access-method selection, standard BFT programming, reply queue register programming, ioaccel1 command preinitialization, and the start of the ioaccel2 BFT2 setup that this chunk finishes.
- The definitions and lifetime of `h->ioaccel2_bft2_regs` mapping are only partially visible; this chunk maps and writes it but does not show an unmap path.
- The allocation/free behavior for ioaccel2 SG chain blocks is defined earlier around `hpsa_allocate_ioaccel2_sg_chain_blocks()` and `hpsa_free_ioaccel2_sg_chain_blocks()`.
- Reply queue teardown is delegated to `hpsa_free_reply_queues()` outside this chunk.
- Refcount correctness in `hpsa_drain_accel_commands()` depends on `cmd_free()`, command allocation paths, and completion paths outside this range.
- SAS host/device entry points are called by scan, add/remove, and PCI removal paths outside this chunk; locking and lifetime guarantees for `h->dev[]`, `device->sas_port`, and `h->sas_host` must be confirmed there.
- `phy_to_shost()` and `shost_to_hba()` resolution for SAS callbacks is outside this chunk; this slice only shows the final lookup from `sas_rphy` to `hpsa_scsi_dev_t`.
- The PCI driver object `hpsa_pci_driver`, SCSI host template setup, and assignment of `sh->transportt = hpsa_sas_transport_template` are defined earlier.
- Struct definitions for `raid_map_data`, `io_accel1_cmd`, and `io_accel2_cmd` are outside this chunk, while their required member offsets are asserted here.

