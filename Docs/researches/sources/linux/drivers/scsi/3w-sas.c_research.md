# Research: sources/linux/drivers/scsi/3w-sas.c

## Purpose

`3w-sas.c` is the Linux SCSI low-level driver for the LSI 3ware 9750 SAS/SATA RAID controller family. It registers a PCI driver named `3w-sas`, exposes a SCSI host, translates SCSI CDBs into firmware execute-SCSI packets, manages Liberator queue/register semantics, handles controller AENs and sense buffers, and exposes privileged management interfaces through sysfs and a `twl` character device.

## Important APIs and Data Structures

The driver uses standard Linux PCI, DMA, SCSI, interrupt, sysfs, mutex, wait-queue, and user-copy APIs. Key external APIs include `pci_enable_device`, `pci_iomap`, `dma_set_mask_and_coherent`, `scsi_host_alloc`, `scsi_add_host`, `request_irq`, `scsi_scan_host`, `sysfs_create_bin_file`, `register_chrdev`, `scsi_dma_map`, `scsi_dma_unmap`, `wait_event_timeout`, `copy_from_user`, and `copy_to_user`.

Important driver functions include `twl_probe`, `twl_remove`, `twl_interrupt`, `twl_scsi_queue_lck`, `twl_scsiop_execute_scsi`, `twl_post_command_packet`, `twl_handle_attention_interrupt`, `twl_aen_read_queue`, `twl_aen_complete`, `twl_aen_drain_queue`, `twl_reset_sequence`, `twl_reset_device_extension`, `twl_fill_sense`, `twl_chrdev_ioctl`, `twl_sysfs_aen_read`, and `twl_sysfs_compat_info`.

The central object is `TW_Device_Extension` from `3w-sas.h`. It stores MMIO base, coherent generic buffers, command packets, separate sense buffers, SCSI command pointers, free queue, request states, counters, host/pci pointers, flags, event queue, ioctl wait state, compatibility info, and an `online` guard.

The firmware-facing structures include `TW_Command_Full`, `TW_Command_Apache`, `TW_Command_Apache_Header`, `TW_Initconnect`, `TW_Event`, `TW_Param_Apache`, and `TW_Ioctl_Buf_Apache`. Unlike `3w-9xxx.c`, SAS uses a separate pool of sense buffers that are posted to the controller and later matched by DMA address in interrupt context.

## Control Flow

Module initialization calls `pci_register_driver`. Probe enables the PCI device, sets bus mastering and MWI, requires a 64-bit coherent DMA mask, allocates a SCSI host and device extension, allocates command/generic/sense buffers, requests PCI regions, maps BAR 1, masks interrupts, runs `twl_reset_sequence`, configures host limits, registers the SCSI host, logs model/firmware/BIOS/PHY count via GET_PARAM, optionally enables MSI, requests IRQ, stores the extension in the global list, unmasks interrupts, scans the SCSI host, creates binary sysfs files for AENs and compatibility info, registers the `twl` character device, and marks the controller online.

SCSI commands enter via `twl_scsi_queue_lck`. The driver rejects queueing while reset is active. Otherwise it allocates a request id, stores the `scsi_cmnd`, and calls `twl_scsiop_execute_scsi`. That function builds an execute-SCSI command with unit, LUN/request id, CDB, and SGL entries, maps the SCSI scatterlist, updates statistics, and posts the command through `twl_post_command_packet`.

Command posting writes command packet DMA addresses to the Liberator inbound queue registers. The reset sequence first performs initconnection, posts all sense buffer DMA addresses to the outbound queue registers, validates controller status, drains pending AENs, and fills the compatibility structure.

Interrupt handling reads `TWL_HISTAT`. Attention interrupts are routed to `twl_handle_attention_interrupt`, which manages controller error and AEN attention work. Response interrupts drain outbound queue entries. If a response points to a sense buffer rather than a normal MFA, the driver searches `sense_buffer_phys`, extracts the request id from the sense header, fills SCSI sense data or copies ioctl sense headers, then reposts that sense buffer. Normal completions unmap DMA, set `DID_OK` when no error was found, report single-SGL residuals, call `scsi_done`, free the request id, and decrement posted count. Internal AEN and ioctl commands complete through `twl_aen_complete` or wake the ioctl wait queue.

Reset recovery masks interrupts, clears doorbell state, optionally blocks SCSI requests for ioctl resets, completes in-flight SCSI commands as `DID_RESET`, reinitializes free queues and states, reruns `twl_reset_sequence`, unmasks interrupts, clears reset state, and unblocks requests if needed.

Remove and shutdown paths remove sysfs files, remove the SCSI host, unregister `twl`, mask interrupts, free IRQ, send shutdown initconnection, clear doorbell interrupts, disable MSI, unmap MMIO, release regions, free coherent allocations, release the host, disable PCI, and update the global controller count. Suspend/resume follows similar shutdown/reinitialization steps.

## Dependencies

This file depends on `3w-sas.h` for Liberator register offsets, register access macros, command opcodes, queue limits, ioctl constants, command layouts, state flags, and `TW_Device_Extension`.

Kernel dependencies include Linux PCI, DMA, interrupt, sysfs, wait-queue, mutex, user access, and SCSI mid-layer facilities. Hardware dependencies are the 3ware 9750 Liberator MMIO queue model, including host inbound and outbound queue registers, doorbell registers, scratchpad readiness bit, host interrupt mask/status registers, and controller-posted sense-buffer behavior.

The driver assumes 64-bit DMA support during probe and resume. It does not fall back to 32-bit masks the way `3w-9xxx.c` does.

## Integration Points

SCSI integration is through `driver_template`, with `queuecommand`, host reset, BIOS geometry, queue-depth changes, device configuration, queue limits, host sysfs groups, and emulated-device flags.

PCI integration is through `twl_pci_tbl` containing the 9750 device id and `twl_driver` with probe/remove, PM callbacks, and shutdown. Sysfs integration adds binary host attributes `3ware_aen_read` and `3ware_compat_info`, restricted to `CAP_SYS_ADMIN`. Character-device integration registers `twl` and supports firmware pass-through ioctl `TW_IOCTL_FIRMWARE_PASS_THROUGH`.

Firmware management integration occurs through AEN handling, GET_PARAM calls for version/model/PHY information, initconnection compatibility negotiation, and posted sense buffer exchange.

## Risks

The sense-buffer matching loop scans all `TW_Q_LENGTH` entries on each sense response and depends on DMA address equality plus a valid firmware-filled request id. Corruption or stale sense headers can misroute completions.

The driver requires 64-bit DMA mask setup. Systems or IOMMUs that cannot satisfy this fail probe/resume rather than falling back.

The character-device open path indexes a global device-extension list by minor and, like the related drivers, can race with removal. The `online` flag protects shutdown/remove entry but does not by itself make minor lookup lifetime-safe.

The reset path can be initiated from ioctl timeout or SCSI error handling. It must coordinate interrupt masking, request completion, queue reinitialization, sense buffer reposting, and SCSI request blocking/unblocking without losing completions.

Sysfs binary AEN export reads raw `TW_Event` records from `event_queue[0]` across the ring size. Consumers depend on the binary layout from `3w-sas.h`, so structure layout changes are user-visible.

## Test and Build Signals

Build signals include clean compilation with `3w-sas.h`, correct `enum scsi_qc_status` queuecommand usage, valid sysfs binary attribute signatures, and no DMA address width type errors.

Runtime probe signals include discovery log messages with controller model, firmware, BIOS, PHY count, successful IRQ registration, SCSI host scan, sysfs binary file creation, and `twl` character-device registration.

Functional validation should cover normal SCSI READ/WRITE, single-SGL residual handling, firmware pass-through ioctl completion and timeout reset, AEN attention handling, sense-buffer error completion, host reset error recovery, remove/shutdown idempotence with `online`, and suspend/resume on MSI and non-MSI configurations.
