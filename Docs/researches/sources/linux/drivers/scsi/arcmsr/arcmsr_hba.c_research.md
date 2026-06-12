# Research: sources/linux/drivers/scsi/arcmsr/arcmsr_hba.c

## Purpose
This file is the main Areca ARC11xx/12xx/16xx/188x SCSI RAID controller driver implementation. It registers the PCI driver and SCSI host template, probes hardware, maps message-unit registers, allocates DMA command queues, posts SCSI commands to firmware, handles interrupts/completions, exposes management-message transfer, and implements suspend/resume, shutdown, abort, and reset behavior.

## Important APIs/Data Structures
- Module parameters control MSI-X/MSI use, host queue depth, per-LUN queue depth, DMA mask preference, firmware date/time syncing, and SCSI command timeout.
- `arcmsr_scsi_host_template` wires the driver into the SCSI mid-layer with `queuecommand`, abort/reset handlers, BIOS geometry, device configuration, queue-depth adjustment, and `arcmsr_host_groups`.
- `arcmsr_device_id_table` maps Areca PCI IDs to adapter types A through F, which drive most hardware-specific switches.
- `arcmsr_pci_driver` supplies `probe`, `remove`, PM, and `shutdown` callbacks.
- `arcmsr_probe()` performs PCI enablement, SCSI host allocation, DMA mask selection, region request, lock/list initialization, register remapping, I/O queue allocation, firmware config discovery, CCB pool allocation, host registration, IRQ setup, IOP init, timers, sysfs setup, and host scan.
- `arcmsr_alloc_ccb_pool()` builds the coherent DMA area for `CommandControlBlock` objects and optional adapter queues, sizes SG capacity from firmware config, initializes the free list, and assigns adapter-specific queue pointers.
- `arcmsr_build_ccb()` converts a Linux `scsi_cmnd` into an Areca firmware CDB with SG32/SG64 entries, data length, CDB bytes, write flag, and page count.
- `arcmsr_post_ccb()` posts a CCB using the adapter-specific inbound queue or doorbell format.
- `arcmsr_interrupt()` dispatches to adapter-specific ISR handlers, which drain doorbell, message, and post queues.
- `arcmsr_iop_message_xfer()` implements management messages carried by SCSI READ_BUFFER/WRITE_BUFFER commands to virtual target 16.

## Control Flow
Normal startup flows from PCI probe to SCSI host registration, IRQ setup, IOP initialization, timer setup, sysfs setup, and `scsi_scan_host()`. Normal I/O enters through `arcmsr_queue_command_lck()`: removed adapters complete with `DID_NO_CONNECT`, target 16 is handled as a virtual management device, and other commands acquire a free CCB, build firmware SG state, and post it to the selected adapter type. Firmware completion interrupts arrive through the registered IRQ wrapper, dispatch by adapter type, drain done queues, translate firmware status into SCSI result/sense data, unmap DMA, return the CCB to the free list, and call `scsi_done()`.

Management-message flow is shared with sysfs. The virtual-device path maps one SG buffer, decodes the Areca control code, reads/writes/clears the driver circular message buffers, may trigger IOP queue transfers, returns firmware-style return codes, and handles special commands such as hello, goodbye/parking, and cache flush. Error handling uses abort and bus-reset callbacks: abort disables outbound interrupts, locates the matching in-flight CCB, polls for completion, and restores interrupts; bus reset coordinates with `ACB_F_BUS_RESET`, resets or reinitializes the IOP, restarts timers, and marks firmware deadlock on repeated timeout.

## Dependencies
The file depends on Linux PCI, DMA mapping, timers, workqueues, reboot/shutdown hooks, interrupts, module parameters, SCSI mid-layer APIs, block queue timeout APIs, scatter-gather helpers, and MMIO accessors. It includes `arcmsr.h` for firmware ABI constants, message-unit structures, CCB/ACB layouts, and sysfs declarations. It also depends on `arcmsr_attr.c` for host attribute groups and binary sysfs allocation/free functions.

## Integration Points
- The PCI ID table is the hardware entry point and provides `id->driver_data` for adapter-type dispatch.
- The SCSI host template is the mid-layer entry point for I/O, EH callbacks, queue-depth adjustment, and host attributes.
- Sysfs integration is explicit: probe calls `arcmsr_alloc_sysfs_attr()`, remove/free paths call `arcmsr_free_sysfs_attr()`, and the template uses `arcmsr_host_groups`.
- Firmware config read populates fields consumed by sysfs attributes and by allocation sizing (`firm_numbers_queue`, `firm_request_len`, `firm_cfg_version`, `firm_PicStatus`).
- Timers and work items refresh device maps, optionally set firmware date/time, and defer message ISR bottom-half handling.
- Type F uses some type E-style doorbell/message helpers but has separate queue/register setup and post-queue handling, so shared code must preserve both layouts.

## Risks
- Hardware-specific switches are broad. A missing adapter-type case can break probe, interrupt handling, reset, cache flush, message transfer, or command posting for one generation.
- DMA and CCB sizing depend on firmware-reported config. Incorrect SG sizing or boundary handling can overrun the coherent CCB area or exceed firmware request limits.
- The command path must return CCBs to the free list on every failure. In `arcmsr_queue_command_lck()`, a build failure completes the SCSI command but does not visibly requeue the allocated CCB in the shown path, which is a review point.
- Interrupt, abort, remove, and reset paths all touch outstanding CCBs and ring queues; race handling depends on interrupt masking, spinlocks, and start/done state checks.
- Management-message buffers are shared by sysfs, virtual SCSI commands, and ISR helpers; lock discipline and flag transitions such as `ACB_F_MESSAGE_WQBUFFER_READED` and `ACB_F_IOPDATA_OVERFLOW` are important.
- Removal handles surprise removal (`PCI_DEVICE_ID == 0xffff`) separately from orderly removal; both must avoid touching invalid MMIO.

## Test/Build Signals
- Compile and link coverage should include both `arcmsr_hba.c` and `arcmsr_attr.c` so `arcmsr_host_groups` and sysfs functions resolve.
- Config/build tests should cover module and built-in forms, MSI-X/MSI parameter combinations, 32-bit and 64-bit DMA masks, and warnings around MMIO pointer casts.
- Runtime testing needs at least representative adapters for types A-F, or targeted fault injection around each switch path.
- I/O tests should exercise normal reads/writes, SG lists with 32-bit and 64-bit DMA addresses, queue-full behavior, target-16 management commands, sysfs message transfer, abort, bus reset, suspend/resume, shutdown, and surprise removal.
