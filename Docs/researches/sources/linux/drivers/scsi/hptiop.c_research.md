# Research: sources/linux/drivers/scsi/hptiop.c

## Purpose
`hptiop.c` is the Linux PCI/SCSI driver implementation for HighPoint RocketRAID 3xxx/4xxx controllers. It binds supported PCI device IDs, maps controller register windows, negotiates firmware configuration, allocates coherent request buffers, submits SCSI commands to the IOP firmware, handles interrupts and completions, exposes host attributes, handles host reset, and tears the adapter down at remove or shutdown.

The implementation supports three hardware communication families through an operation table: Intel-based IOP, Marvell-based IOP, and MVFrey-based IOP.

## Important APIs/Data Structures
The central runtime state is `struct hptiop_hba` from `hptiop.h`, stored in `Scsi_Host.hostdata`. This file initializes its adapter operations, PCI device pointer, firmware/configuration limits, request free list, DMA request pool, reset state, and family-specific register/memory fields.

`struct hptiop_adapter_ops` provides the family abstraction. Static instances `hptiop_itl_ops`, `hptiop_mv_ops`, and `hptiop_mvfrey_ops` supply wait-ready, internal allocation, BAR mapping, interrupt enable/disable, get/set config, interrupt dispatch, message posting, request posting, DMA mask, reset-communication, and host physical-address flag behavior.

The SCSI midlayer integration is `driver_template`. It wires `queuecommand`, host reset, info string, sysfs host groups, device configuration, queue-depth adjustment, and per-command private storage size. `DEF_SCSI_QCMD(hptiop_queuecommand)` wraps the locked queuecommand implementation.

Important runtime functions include `hptiop_probe`, `hptiop_remove`, `hptiop_shutdown`, `hptiop_intr`, `hptiop_queuecommand_lck`, `hptiop_finish_scsi_req`, `hptiop_buildsgl`, `hptiop_reset_hba`, `iop_send_sync_msg`, family-specific `iop_intr_*`, `iop_get_config_*`, `iop_set_config_*`, `hptiop_post_req_*`, and internal memory allocation/free helpers.

The PCI integration is `hptiop_pci_driver` with `hptiop_id_table`, `hptiop_probe`, `hptiop_remove`, and `hptiop_shutdown`. The module entry points are `hptiop_module_init` and `hptiop_module_exit`.

## Control Flow
Module load prints the driver name/version and registers the PCI driver. PCI matching selects one of the operation tables through `id->driver_data`.

Probe enables the PCI device, sets bus mastering, chooses a DMA mask from the selected operation table, requests PCI regions, allocates a SCSI host plus `struct hptiop_hba`, initializes wait queues and reset counters, maps family-specific BARs, waits for firmware readiness, optionally allocates family-specific internal memory, retrieves firmware configuration, derives host limits, optionally resets MVFrey communication queues, sends set-config, registers IRQ handling, allocates per-request coherent DMA buffers, starts firmware background tasks, adds the SCSI host, and starts SCSI scanning.

SCSI command flow begins in `hptiop_queuecommand_lck`. It takes a request from the free list, rejects invalid channel/target/lun combinations, DMA maps the SCSI scatterlist into IOP SG entries, fills an `IOP_REQUEST_TYPE_SCSI_COMMAND` request with CDB, transfer length, target address, pending result, and size, then posts it through the selected family operation.

Interrupt flow enters `hptiop_intr`, which locks the host lock and delegates to `hba->ops->iop_intr`. Intel-based hardware drains an outbound queue and dispatches host or IOP request callbacks. Marvell hardware reads outbound doorbells and a circular outbound queue. MVFrey hardware handles doorbell messages and list-based completions with a shadow consumer pointer. SCSI completions converge on `hptiop_finish_scsi_req`, which unmaps DMA, translates IOP result codes to SCSI results, copies sense data for check condition, calls `scsi_done`, and returns the request to the free list.

Synchronous control flow uses `iop_send_sync_msg` or family-specific sync request helpers. They disable interrupts, post a message or request, poll the relevant interrupt handler while sleeping in 1 ms intervals, and wait for `hba->msg_done`.

Reset flow posts `IOPMU_INBOUND_MSG0_RESET`, waits up to 60 seconds for the message callback to clear `resetting`, and restarts background tasks. Shutdown sends `IOPMU_INBOUND_MSG0_SHUTDOWN` and disables outbound interrupts.

Remove flow removes the SCSI host, shuts down the IOP, frees the IRQ, frees all coherent request buffers, frees family-specific internal memory, unmaps BARs, releases PCI regions, clears driver data, disables the PCI device, and releases the SCSI host.

## Dependencies
This file depends on Linux kernel module, PCI, DMA, interrupt, delay, spinlock, user access, MMIO, division, and SCSI midlayer headers. It includes local `hptiop.h`, which supplies hardware register layouts, request formats, result codes, HBA state, adapter operations, and command-private storage.

It uses SCSI APIs such as `scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`, `scsi_remove_host`, `scsi_done`, `scsi_dma_map`, `scsi_dma_unmap`, `scsi_for_each_sg`, `scsi_set_resid`, `scsi_change_queue_depth`, and SCSI result constants. It uses PCI APIs such as `pci_enable_device`, `pci_set_master`, `pci_request_regions`, `pci_resource_start`, `pci_resource_len`, `pci_set_drvdata`, and `pci_register_driver`.

## Integration Points
The file integrates with Kbuild through the driver object selected by the SCSI tree. It integrates with PCI through the device ID table, `MODULE_DEVICE_TABLE`, and `pci_driver`. It integrates with the SCSI midlayer through `driver_template`, host allocation, queuecommand, reset handling, device configuration, and host sysfs attributes.

Firmware integration uses IOP request headers, config/set-config requests, synchronous messages such as NOP, reset, shutdown, start/stop background task, and family-specific queue/register protocols. The operation table isolates those protocols so the generic SCSI path can post requests without knowing the hardware family.

Sysfs integration exposes `driver-version` and `firmware-version` as host attributes. Device queue integration clamps queue depth to `hba->max_requests`, and tape devices get `lim->max_hw_sectors = 8192`.

## Risks
Probe has many staged resources and error labels. The code calls `hba->ops->internal_memfree(hba)` on the `unmap_pci_bar` path even for families where allocation may not have occurred; the family free helpers tolerate this differently, so changes to allocation ordering need careful unwind review.

The request free list is manipulated by queueing and completion paths under the SCSI host lock in normal interrupt flow, but helper functions themselves are lock-free. Any new call site must preserve the same serialization assumptions.

`hptiop_buildsgl` uses `BUG_ON` for DMA mapping failures and SG count overflow. That turns some recoverable conditions into kernel crashes and makes max-SG negotiation important.

Synchronous message paths poll interrupt handlers while interrupts are disabled. If a family-specific handler requires state that is not initialized yet, or if `msg_done` is not set for a firmware response, probe/reset/shutdown can time out.

Completion result translation is compact. Check condition copies sense bytes from `req->sg_list`, so request layout and firmware sense placement must remain consistent with `hptiop.h`.

MVFrey queue setup depends on hardware-provided list count and pointer toggle semantics. Incorrect list count, DMA address shifting, or consumer pointer handling can corrupt completion processing.

## Test/Build Signals
Build signals include successful compilation of `hptiop.c` with `hptiop.h`, valid `struct scsi_host_template` fields, no missing PCI/SCSI symbols, and successful module registration symbols through `module_init` and `module_exit`.

Probe/runtime signals include PCI enable and DMA mask success, BAR mapping success for each family, firmware-ready detection, get-config and set-config success, request IRQ success, coherent request allocation for all configured requests, SCSI host addition, and SCSI scan discovering expected devices.

I/O validation should cover normal read/write commands, zero-SG commands, SG entries up to `max_sg_descriptors`, invalid target rejection, check condition sense propagation, busy/reset/fail result translation, request reuse after completion, and queue-depth clamping.

Lifecycle validation should cover interrupt handling for Intel, Marvell, and MVFrey families; host reset completion and timeout; shutdown message timeout handling; probe failure at each allocation/setup stage; remove after successful probe; and sysfs reads of driver and firmware version.
