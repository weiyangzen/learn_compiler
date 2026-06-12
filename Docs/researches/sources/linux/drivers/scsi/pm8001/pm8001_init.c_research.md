# Research: sources/linux/drivers/scsi/pm8001/pm8001_init.c

## Purpose

`pm8001_init.c` is the module, PCI, SCSI host, and libsas initialization layer for the PMC-Sierra/Adaptec/ATTO PM8001-family SAS/SATA host adapter driver. It binds supported PCI IDs to chip descriptors, allocates and wires `Scsi_Host`, `sas_ha_struct`, `pm8001_hba_info`, PHY/port arrays, DMA queue memory, CCB tag storage, interrupts, tasklets, and workqueue state, then registers the host with SCSI and libsas.

It also owns teardown, suspend, and resume for the adapter. Runtime I/O and error handling are delegated through the libsas transport callbacks implemented in `pm8001_sas.c` and through hardware-specific functions reached via `PM8001_CHIP_DISP`.

## Important APIs and Data Structures

- Module parameters: `logging_level`, `link_rate`, `use_msix`, `use_tasklet`, `read_wwn`, and `pcs_event_log_severity` tune diagnostics, PHY rates, interrupt mode, WWN sourcing, and event logging.
- `pm8001_chips[]` maps chip enum values to encryption support, PHY count, and dispatch table (`pm8001_8001_dispatch` or `pm8001_80xx_dispatch`).
- Global state includes `hba_list`, `pm8001_wq`, `pm8001_stt`, and monotonically assigned `pm8001_id`.
- `pm8001_sht` is the SCSI host template. It uses `LIBSAS_SHT_BASE`, sets queue and scatter-gather limits, exposes sysfs groups, tracks queue depth, and maps blk-mq queues through `pm8001_map_queues()`.
- `pm8001_transport_ops` is the libsas domain function template. It connects device discovery, task execution, PHY control, task management, reset, query, port formation, and TMF completion callbacks to functions mostly implemented in `pm8001_sas.c`.
- `pm8001_phy_init()` initializes each `pm8001_phy` and embedded `asd_sas_phy`, including role, link-rate bounds, SAS address pointer, frame buffer pointer, and back-pointers to the HBA and libsas HA.
- `pm8001_alloc()` initializes locks, IRQs, PHY/port slots, MPI memory region descriptors, inbound/outbound queue descriptors, device slots, and DMA memory backing those regions.
- `pm8001_init_ccb_tag()` sizes the command pool from firmware `max_out_io`, reserves low tags in `rsvd_tags`, allocates `ccb_info`, and allocates per-CCB PRD DMA memory.

## Control Flow

Module load starts in `pm8001_init()`: it reconciles tasklet/MSI-X settings, creates the `pm80xx` workqueue, attaches the libsas transport with `pm8001_transport_ops`, and registers `pm8001_pci_driver`. Module exit unregisters the PCI driver, releases the transport, and destroys the workqueue.

PCI probe is the main setup path. `pm8001_pci_probe()` enables the PCI device, sets bus mastering and command bits, requests BAR regions, configures a 44-bit DMA mask fallback to 32-bit, allocates `Scsi_Host`, allocates `sas_ha_struct`, prepares libsas arrays, and calls `pm8001_pci_alloc()`. That helper fills HBA identity fields, chooses chip info and IOMB size, initializes tasklets, maps BARs, and calls `pm8001_alloc()` to request IRQs and DMA memory.

After HBA allocation, probe performs chip soft reset and chip initialization through the dispatch table, initializes CCB tags, runs chip post-init, configures blk-mq host queues for multi-vector setups, adds the SCSI host, enables interrupts, configures thermals for non-SPC chips, reads or synthesizes SAS addresses, applies PHY settings, finalizes libsas HA pointers, registers the HA with libsas, adds the HBA to `hba_list`, marks runtime state, and starts SCSI scanning.

Interrupt setup is split between `pm8001_request_irq()`, `pm8001_setup_msix()`, and `pm8001_request_msix()`. MSI-X is preferred when enabled and supported; chip 8001 gets one vector, while newer chips request up to `PM8001_MAX_MSIX_VEC` with affinity and reserve vector 0 for housekeeping. INTx fallback registers `pm8001_interrupt_handler_intx()`. Interrupt handlers call `pm8001_handle_irq()`, which checks chip ownership, either services the ISR directly or schedules the vector tasklet.

Removal unregisters libsas and SCSI host state, deletes the HBA from `hba_list`, disables interrupts, soft-resets the chip, frees IRQs/tasklets, drops the SCSI host, releases per-CCB PRD memory, frees device and CCB arrays, frees DMA regions/BAR mappings/HBA memory through `pm8001_free()`, then releases libsas arrays, PCI regions, and the PCI device.

Suspend blocks libsas/SCSI progress, flushes work, disables interrupts, resets the chip, and frees IRQ/tasklets. Resume reestablishes DMA mask, prepares libsas resume, reinitializes the chip, disables stale interrupt state, requests IRQs, reinitializes tasklets, reenables vectors, applies required delay for 8070/8072, starts all PHYs, and resumes libsas.

## Dependencies

- Kernel PCI APIs: device enable/disable, region requests, BAR resource inspection, DMA mask setup, MSI-X vector allocation, IRQ vector lookup, and driver registration.
- SCSI core and blk-mq: `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, queue mapping, host limits, host removal, request blocking, and host lifetime management.
- libsas: transport attachment, HA registration/removal/suspend/resume, `sas_ha_struct`, `asd_sas_phy`, `asd_sas_port`, and domain callback registration.
- DMA APIs: coherent allocation/free for MPI regions and per-CCB PRD buffers.
- Chip dispatch functions from `pm8001_sas.h`, with implementations outside this file: reset, init, BAR mapping cleanup, ISR, queue command formatting, NVMD access, interrupt enable/disable, PHY start, thermal setup, and fatal-error checks.

## Integration Points

- The SCSI host template routes scanning to `pm8001_scan_start()` and `pm8001_scan_finished()` and runtime queue mapping to `pm8001_map_queues()`.
- The libsas domain template routes discovery, I/O submission, PHY control, aborts, resets, task queries, and port formation to the SAS path.
- `pm8001_init_sas_add()` integrates with firmware NVMD/VPD/EEPROM reads via `get_nvmd_req()` and completion callbacks populated elsewhere.
- `pm8001_configure_phy_settings()` integrates vendor-specific PHY profile programming through `pm8001_set_phy_profile()` and `pm8001_set_phy_profile_single()`.
- `hba_list` exposes active adapters to other driver components, while `pm8001_wq` is shared by event/work handling code declared in the header.
- PCI ID entries select the chip enum used by both initialization and later dispatch behavior.

## Risks

- Error unwinding is complex and asymmetric. Some probe failures after partial allocation jump to labels that assume earlier resources exist, so changes must preserve the initialization order.
- `pm8001_alloc()` returns `1` on failure instead of its negative `rc` in several paths, while callers treat any nonzero as failure. This is safe for branching but loses error specificity.
- MSI-X request error cleanup loops use the current `i` vector in `free_irq()` inside a loop indexed by `j`; this pattern is suspicious and should be reviewed carefully before modifying interrupt setup.
- Completion waits for NVMD and PHY operations depend on firmware responses; missing completion paths can hang where plain `wait_for_completion()` is used.
- `pm8001_free()` flushes the shared workqueue and frees HBA memory, so pending work must not retain stale HBA pointers after teardown ordering changes.
- The module parameter descriptions for `use_msix`, `use_tasklet`, and `read_wwn` use the same `MODULE_PARM_DESC(zoned, ...)` name, which looks inconsistent with the parameters.
- Resume error handling removes the SCSI host on failure but does not mirror full probe teardown, so suspend/resume changes have a high lifetime-management risk.

## Test and Build Signals

- Build coverage should compile this file with the rest of the pm8001 driver and catch prototype drift against `pm8001_sas.h`, chip dispatch tables, SCSI/libsas APIs, and PCI PM ops.
- Useful static checks include sparse/Smatch-style validation of `__iomem` usage, IRQ cleanup, DMA coherent sizes, and probe/remove lifetime.
- Runtime smoke signals are PCI probe success, `scsi_add_host()` success, `sas_register_ha()` success, visible SCSI scan, correct interrupt mode selection, and no timeout from `pm8001_init_sas_add()`.
- Suspend/resume testing should verify IRQ re-request, tasklet reinitialization, PHY restart completion, and libsas resume without lost devices.
- Hardware-specific validation should cover chip 8001 single-vector behavior, non-8001 multi-vector MSI-X, INTx fallback, ATTO 12G PHY profile handling, and WWN read-disabled fallback.
