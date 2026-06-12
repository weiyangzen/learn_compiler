# Research: sources/linux/drivers/ata/libata-scsi.c

## Purpose
`libata-scsi.c` is the SATL-facing bridge that makes ATA and ATAPI devices appear as SCSI devices. It configures `scsi_device` instances, translates supported SCSI CDBs into ATA taskfiles or ATAPI packet commands, simulates mandatory SCSI responses that ATA devices do not natively provide, and coordinates hotplug/rescan/offline flows between libata error handling and the SCSI midlayer.

## Important APIs/Data Structures
- `ata_scsi_queuecmd()`, `__ata_scsi_queuecmd()`: main entry points from the SCSI host template into libata command handling.
- `ata_scsi_translate()`, `ata_get_xlat_func()`: allocate an `ata_queued_cmd`, select the proper translator, and submit the command.
- `ata_scsi_simulate()`: handles SCSI commands that are synthesized entirely in software, such as `INQUIRY`, `MODE SENSE`, `READ CAPACITY`, `REPORT LUNS`, and parts of `MAINTENANCE IN`.
- Translators including `ata_scsi_rw_xlat()`, `ata_scsi_verify_xlat()`, `ata_scsi_flush_xlat()`, `ata_scsi_pass_thru()`, `ata_scsi_mode_select_xlat()`, `ata_scsi_write_same_xlat()`, `ata_scsi_zbc_in_xlat()`, `ata_scsi_zbc_out_xlat()`, and `ata_scsi_security_inout_xlat()`.
- Completion and defer helpers: `ata_scsi_qc_complete()`, `ata_scsi_qc_issue()`, `ata_scsi_deferred_qc_work()`, `ata_scsi_requeue_deferred_qc()`.
- Discovery and lifecycle helpers: `ata_scsi_add_hosts()`, `ata_scsi_scan_host()`, `ata_scsi_offline_dev()`, `ata_scsi_hotplug()`, `ata_scsi_dev_rescan()`, `ata_scsi_user_scan()`.
- Key structures are `struct ata_port`, `struct ata_link`, `struct ata_device`, `struct ata_queued_cmd`, `struct scsi_cmnd`, `struct scsi_device`, and queue-facing `struct queue_limits`.
- Shared buffers and attributes include `ata_scsi_rbuf`, `ata_common_sdev_groups`, and the unload-heads sysfs attribute pair.

## Control Flow
- On command submission, `ata_scsi_queuecmd()` resolves the `ata_device` from the `scsi_device`, holds `ap->lock`, and rejects work when libata EH is pending.
- `__ata_scsi_queuecmd()` chooses one of three paths: ATA-device translation, ATAPI packet relay, or pure simulation. Bad CDB length exits early with `DID_ERROR`.
- Translation flows allocate a QC with `ata_scsi_qc_new()`, let the translator populate `qc->tf` / `qc->cdb`, then hand off through `ata_scsi_qc_issue()`. That defer layer integrates driver `qc_defer()` policy, storing a single non-NCQ deferred command on `link->deferred_qc` when necessary.
- Completion runs through `ata_scsi_qc_complete()`, which generates SAT-compliant sense for ATA pass-through, ATA error sense for normal failures, frees the QC, completes the SCSI command, and opportunistically schedules deferred work.
- Simulated commands use `ata_scsi_rbuf_fill()` to build standards-visible responses in a shared response buffer and copy them to the request SG list. `INQUIRY`, `MODE SENSE`, `READ CAPACITY`, and `REPORT LUNS` are synthesized from ATA identify data and libata device flags.
- Device configuration flow is split between `ata_scsi_sdev_init()`, `ata_scsi_sdev_config()`, `ata_scsi_sdev_configure()`, and `ata_scsi_dev_config()`, which create device links for PM ordering, size DMA drain buffers for ATAPI, set queue depth from NCQ capability, and advertise runtime start/stop management.
- Hotplug flow runs after EH through `ata_scsi_hotplug()`: detach devices marked `ATA_DFLAG_DETACHED`, then rescan with `ata_scsi_scan_host()`. User scans set EH probe/reset bits and then wait for EH completion.

## Dependencies
- Uses libata core helpers from `libata.h` and sibling implementation units, including `ata_build_rw_tf()`, `ata_qc_issue()`, `ata_qc_free()`, `ata_exec_internal()`, `ata_wait_ready()`, `atapi_check_dma()`, `ata_eh_*` routines, and identify-data accessors.
- Depends heavily on SCSI core APIs such as `scsi_build_sense()`, `scsi_set_sense_information()`, `scsi_change_queue_depth()`, `__scsi_add_device()`, `scsi_remove_device()`, `scsi_rescan_device()`, and event helpers like `sdev_evt_send_simple()`.
- Integrates with block-layer request state via `struct request`, queue limits, SG helpers, and DMA-drain support.
- Optional behavior is gated by device flags and feature probes, including NCQ, TRIM, ZAC/ZBC, trusted commands, CDL, ACPI-managed restart, and OF device-node assignment.

## Integration Points
- Provides the SCSI-facing half of libata host registration through `ata_scsi_add_hosts()`, while `libata-transport.c` supplies `ata_scsi_transportt`.
- Consumes controller-specific execution via port operations below it; after translation, the actual issuance path is handled by lower layers such as `libata-sff.c` or AHCI-specific code.
- Links error handling to the SCSI view: EH can offline or detach devices, while pass-through and mode-select commands can schedule delayed SCSI rescans so the upper layer sees changed device capabilities.
- Supports SAT-visible management surfaces including ATA pass-through(12/16/32), mode page emulation, report supported opcodes, zone reporting/management, and security protocol in/out when the device is marked trusted.

## Risks
- The file centralizes many SAT compatibility rules; incorrect field validation or sense synthesis can break user space tools even when the ATA command itself succeeds.
- `ata_scsi_rbuf` is a shared static buffer protected by `ata_scsi_rbuf_lock`; future changes that bypass the lock would create cross-command data corruption.
- Deferred-command handling allows only one stored non-NCQ QC per link; controller-specific `qc_defer()` behavior must stay aligned with that assumption or requests may be spuriously requeued or dropped.
- Several translations mutate persistent device flags (`ATA_DFLAG_D_SENSE`, `ATA_DFLAG_CDL_ENABLED`, trusted support state exposure). Errors here alter later protocol behavior, not just the current command.
- Hotplug and rescan code mixes SCSI locks, libata spinlocks, and workqueues. Ordering mistakes would risk use-after-free on `dev->sdev` or missed detach events.

## Test/Build Signals
- Compile/build signal comes from broad symbol export and linkage into the libata SCSI host template path; many functions are `EXPORT_SYMBOL_GPL`, so signature regressions would surface quickly at build time.
- Runtime validation signals include successful `scsi_add_host_with_dma()` registration, correct queue depth negotiation, media-change events, and successful rescans after pass-through or EH-triggered topology changes.
- Translation correctness is best exercised by SAT-visible tools: `INQUIRY`, `MODE SENSE/SELECT`, ATA pass-through, flush/verify, discard via `WRITE SAME`, zone commands, and trusted command gating.
- Error-path coverage matters: malformed CDB lengths, invalid fields, out-of-range LBAs, ATAPI DMA drain behavior, and deferred-queue requeue behavior are all explicitly encoded and should be tested.
