# Research: sources/linux/drivers/scsi/be2iscsi/be_main.c

## Purpose

`be_main.c` is the main Linux PCI/SCSI/iSCSI transport driver body for the Emulex/Broadcom `be2iscsi` adapter family. It registers the iSCSI transport and PCI driver, probes supported adapter IDs, allocates host and hardware queues, maps PCI BARs, drives interrupt and completion handling, posts iSCSI work requests, integrates with libiscsi task/session callbacks, exposes sysfs attributes, and manages adapter recovery/removal.

## Important APIs/Data Structures

The file defines module parameters for IO poll budget, MSI-X enablement, maximum physically contiguous DMA allocation, and `beiscsi_log_enable`. Its SCSI entry point is the `beiscsi_sht` `scsi_host_template`, which wires queueing to `iscsi_queuecommand`, error handling to `beiscsi_eh_abort()` and `beiscsi_eh_device_reset()`, and host attributes to the `beiscsi` attribute group.

The primary transport surface is `beiscsi_iscsi_transport`. It binds libiscsi callbacks to driver-specific session/connection code from adjacent `be_iscsi` files and to local callbacks such as `beiscsi_task_xmit()`, `beiscsi_cleanup_task()`, `beiscsi_alloc_pdu()`, `beiscsi_parse_pdu()`, and `beiscsi_bsg_request()`.

The PCI surface is `beiscsi_pci_driver`, with `beiscsi_dev_probe()`, `beiscsi_remove()`, supported PCI IDs, and EEH/AER handlers. The module init/exit routines register and unregister the iSCSI transport and PCI driver.

Local state revolves around `struct beiscsi_hba` from `be_main.h`, queue objects inside `struct hwi_context_memory`, MCC state inside `struct be_ctrl_info`, `struct beiscsi_conn`, `struct beiscsi_io_task`, `struct wrb_handle`, and `struct sgl_handle`.

## Control Flow

Probe starts in `beiscsi_dev_probe()`: enable PCI, allocate a SCSI host/private HBA, select adapter generation and WRB format, initialize controller mailbox memory/BAR mappings, fetch firmware configuration, derive sizing parameters, allocate DMA-backed memory, create hardware queues, initialize SGL/CID tables, allocate the workqueue, initialize irq-poll/MCC work, request IRQs, enable interrupts, add the SCSI host, set the online bit, start boot-target discovery, create default iSCSI interfaces, and arm EQ-delay and hardware-health work.

Port initialization is layered. `beiscsi_get_memory()` computes memory requirements and allocates DMA fragments. `hwi_init_controller()` binds controller context memory, initializes global PDU templates, WRB handles, async PDU contexts, then calls `hwi_init_port()`. `hwi_init_port()` creates EQs, MCC queues, CQs, default PDU header/data queues, posts default PDU buffers, posts SGL pages/template headers, creates WRB rings, and builds CID-to-async-CRI maps. `beiscsi_init_port()` then initializes SGL handles and CID/session tables.

IO submission starts when libiscsi calls `beiscsi_alloc_pdu()` and later `beiscsi_task_xmit()`. `beiscsi_alloc_pdu()` allocates a BHS DMA buffer and IO or management SGL/WRB handles, encodes the driver ITT as WRB index plus SGL index, and stores the libiscsi ITT. `beiscsi_task_xmit()` maps SCSI scatterlists for SCSI commands and selects generation-specific `beiscsi_iotask()` or `beiscsi_iotask_v2()`, while management/login/logout/text/TMF commands use `beiscsi_mtask()`. These routines populate WRB fields and SGEs, update chained WRB pointers, byte-swap for hardware, and ring the connection doorbell.

Completion flow starts from INTx or MSI-X ISRs. MSI-X IO vectors schedule `irq_poll`; MCC completions are queued to `beiscsi_mcc_work()`. `be_iopoll()` drains EQ entries, rings EQ doorbells, and calls `beiscsi_process_cq()`. `beiscsi_process_cq()` decodes CQE codes, resolves CID to endpoint/connection, dispatches solicited command completions to `hwi_complete_cmd()`, gathers unsolicited/default-PDU fragments, handles driver messages, reports connection-killed events to libiscsi, and rings the CQ doorbell. `hwi_complete_cmd()` maps CQE fields to a common structure and completes SCSI IO, logout, TMF, and NOP responses.

Unsolicited PDU handling uses async header/data handles. `beiscsi_hdl_get_handle()` validates a CQE against posted buffers, `beiscsi_hdl_gather_pdu()` chains header/data fragments by CRI, and `beiscsi_hdl_fwd_pdu()` forwards complete PDUs to libiscsi through `__iscsi_complete_pdu()`, then reposts consumed buffers.

Error handling includes SCSI EH invalidation via `beiscsi_eh_abort()` and `beiscsi_eh_device_reset()`, health polling via `beiscsi_hw_health_check()`, TPE recovery scheduling, EEH callbacks, session-failure work, and `beiscsi_recover_port()`, which disables and re-enables the port. Removal disables health work, destroys iSCSI interfaces, removes the SCSI host, disables the port, destroys boot sysfs objects, frees memory/BARs/mailbox DMA, and disables PCI.

## Dependencies

The file depends heavily on Linux PCI, DMA, interrupt, workqueue, timer, irq-poll, bsg, SCSI, libiscsi, iSCSI transport, and iSCSI boot sysfs APIs. It includes `be_main.h`, `be_iscsi.h`, `be_mgmt.h`, and `be_cmds.h`; command creation, firmware config, MCC wait/completion, async-event processing, interface operations, and endpoint/session helpers are called through those headers.

Hardware access depends on MMIO doorbell/CSR mappings, `AMAP_GET_BITS`/`AMAP_SET_BITS` field helpers, queue helper macros/functions, endian conversion helpers, and firmware opcodes and CQE codes defined outside this file.

## Integration Points

The main integration points are the kernel SCSI midlayer (`scsi_host_template`), open-iscsi/libiscsi (`iscsi_transport` callbacks), PCI core (`pci_driver` and EEH handlers), bsg vendor commands, sysfs host attributes, iSCSI boot sysfs ksets, workqueues/timers, and firmware mailbox/MCC command infrastructure.

`be_main.c` also integrates with management routines in `be_mgmt.c`: SCSI EH uses `beiscsi_mgmt_invalidate_icds()`, BSG vendor requests use `mgmt_vendor_specific_fw_cmd()`, boot work uses `beiscsi_boot_*()` helpers, EQ delay work calls `beiscsi_modify_eq_delay()`, and connection offload uses `beiscsi_offload_cxn_v0()`/`beiscsi_offload_cxn_v2()`.

## Risks

Resource lifetime is complex: probe has many staged allocations, and recovery/removal must unwind DMA queues, interrupts, irq-poll state, MCC tags, work items, timers, boot objects, and SCSI host references in the right order. Any missed ordering can lead to DMA after free, stale CQE handling, or work running after teardown.

Concurrency is a major risk. Completion handlers, SCSI EH, task cleanup, boot/MCC callbacks, session failure work, and port recovery all touch shared HBA, task, and queue state. The file uses spinlocks, mutexes, waitqueues, online/error bits, and work cancellation, but regressions around task references or state bits could cause double-free, leaked WRB/SGL handles, or completing tasks after libiscsi cleanup.

Hardware format branching is another risk. BE2/BE3 and BE4/Skyhawk WRBs and CQEs have different bit layouts; mistakes in `iotask_fn`, CQE decoding, invalidation, or context update fields would be adapter-family-specific and hard to catch without hardware.

## Test/Build Signals

Build signals are kernel compilation with `CONFIG_BE2ISCSI`/related SCSI and iSCSI transport dependencies enabled, plus warnings from pointer arithmetic, endian conversions, or deprecated PCI/MSI APIs. Runtime signals include successful module load, PCI probe logs, `iscsi_host_add()` success, queue creation logs, interrupt registration, online state transition, sysfs attribute reads, bsg vendor command completion, iSCSI login/session creation, SCSI IO completion, boot target sysfs creation when firmware boot sessions exist, and recovery behavior under firmware/PCI errors.
