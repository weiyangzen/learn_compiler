# Research: sources/linux/drivers/scsi/3w-9xxx.c

## Purpose

`3w-9xxx.c` is the Linux SCSI low-level driver for 3ware 9000-series PCI storage controllers. It registers a `pci_driver`, exposes a SCSI host, translates SCSI commands into 3ware firmware command packets, handles interrupts and reset recovery, and provides a privileged character-device ioctl path named `twa` for firmware pass-through and event/compatibility queries.

This driver targets `PCI_DEVICE_ID_3WARE_9000`, `9550SX`, `9650SE`, and `9690SA` controllers. It supports optional MSI via the `use_msi` module parameter, otherwise it requests a shared INTx IRQ.

## Important APIs and Data Structures

The driver uses Linux PCI, DMA, interrupt, SCSI mid-layer, sysfs, character-device, and user-copy APIs. Important external calls include `pci_enable_device`, `dma_set_mask_and_coherent`, `scsi_host_alloc`, `scsi_add_host`, `request_irq`, `scsi_scan_host`, `register_chrdev`, `scsi_dma_map`, `scsi_dma_unmap`, `wait_event_timeout`, `copy_from_user`, and `copy_to_user`.

Important internal APIs include `twa_probe`, `twa_remove`, `twa_interrupt`, `twa_scsi_queue_lck`, `twa_scsiop_execute_scsi`, `twa_post_command_packet`, `twa_reset_sequence`, `twa_reset_device_extension`, `twa_chrdev_ioctl`, `twa_aen_read_queue`, `twa_aen_complete`, and `twa_aen_drain_queue`.

The central data structure is `TW_Device_Extension`, allocated as SCSI host private data. It stores MMIO base address, DMA command packet buffers, per-request SCSI commands, free and pending queues, request state, event queue state, ioctl lock and wait queue, compatibility information, and runtime statistics. Command wire formats come from `3w-9xxx.h`, especially `TW_Command_Full`, `TW_Command_Apache`, `TW_Command_Apache_Header`, `TW_Initconnect`, `TW_Event`, and `TW_Ioctl_Buf_Apache`.

The driver tracks request states with `TW_S_INITIAL`, `TW_S_STARTED`, `TW_S_POSTED`, `TW_S_PENDING`, `TW_S_COMPLETED`, and `TW_S_FINISHED`. It tracks global reset/MSI/attention state through bit flags such as `TW_IN_RESET`, `TW_USING_MSI`, and `TW_IN_ATTENTION_LOOP`.

## Control Flow

Module initialization calls `pci_register_driver` with `twa_driver`. Probe enables the PCI device, sets bus mastering and DMA masks, allocates a SCSI host and `TW_Device_Extension`, allocates coherent command/generic buffers, requests PCI regions, maps the controller BAR, disables interrupts, performs `twa_reset_sequence`, configures SCSI host limits, registers the SCSI host, optionally enables MSI, requests the IRQ, enables controller interrupts, scans the SCSI bus, and registers the `twa` character device.

SCSI I/O enters through `twa_scsi_queue_lck`. If the controller is resetting or unsupported LUNs are requested, the command is rejected or completed immediately. Otherwise a request id is allocated, the `scsi_cmnd` is stored in `tw_dev->srb`, and `twa_scsiop_execute_scsi` builds an Apache-style execute-SCSI command. It maps scatter-gather DMA, handles the fallback generic buffer path for small unmapped transfers, fills CDB, unit, LUN, and SGL fields, updates statistics, then calls `twa_post_command_packet`.

`twa_post_command_packet` writes the command packet DMA address into the controller queue registers. For `9650SE` and `9690SA`, it uses the large queue register path and writes low then high address halves. If the firmware command queue is full, non-internal commands return `SCSI_MLQUEUE_HOST_BUSY`; internal commands can be placed on the pending queue and command interrupts are unmasked.

Interrupt handling reads the status register, ignores unrelated interrupts, bails during reset, decodes error bits, clears host and attention interrupts, reads AENs when attention is set, drains pending commands when command interrupts fire, and drains responses when response interrupts fire. For SCSI responses it fills sense data on errors, unmaps DMA, completes the SCSI command, frees the request id, and decrements posted count. For internal AEN or ioctl requests, it calls the matching completion path or wakes the ioctl wait queue.

Reset flow sets `TW_IN_RESET`, disables/masks interrupts, completes outstanding SCSI commands with `DID_RESET`, resets queues and counters, runs `twa_reset_sequence`, re-enables interrupts, clears the reset bit, and releases blocked ioctl state. Error recovery uses `twa_scsi_eh_reset`, while ioctl timeouts also invoke reset.

Remove and shutdown paths stop SCSI discovery, unregister the character device, disable interrupts, free the IRQ, send a shutdown `initconnection`, clear interrupts, disable MSI if active, unmap MMIO, release regions, free DMA allocations, drop the SCSI host, and disable the PCI device. Suspend/resume mirrors shutdown/reinitialization with IRQ and MSI handling.

## Dependencies

This file depends directly on `3w-9xxx.h` for register macros, status bits, command opcodes, ioctl constants, wire structures, request states, and controller IDs. Kernel dependencies include `<linux/pci.h>`, `<linux/interrupt.h>`, `<linux/moduleparam.h>`, `<linux/mutex.h>`, `<linux/uaccess.h>`, `<asm/io.h>`, and SCSI headers such as `<scsi/scsi_host.h>` and `<scsi/scsi_cmnd.h>`.

Hardware dependencies are the 3ware 9000-family MMIO register interface and firmware command protocol. The code has controller-specific branches for original 9000 devices versus newer 9550SX/9650SE/9690SA variants, especially BAR selection, max target count, queue register addressing, and LUN support based on firmware SRL.

## Integration Points

Primary kernel integration is the SCSI host template `driver_template`, which supplies `queuecommand`, host reset error handling, BIOS geometry, queue depth changes, device configuration, queue limits, and host sysfs groups. Runtime statistics are exposed through a `stats` host attribute.

PCI integration is through `twa_pci_tbl` and `twa_driver`. Power-management integration uses `SIMPLE_DEV_PM_OPS` with suspend/resume callbacks. Character-device integration registers the global major for `twa` and exposes firmware pass-through, compatibility info, event queue navigation, and management locking ioctls.

Event integration is through firmware AENs. Attention interrupts trigger internal GET_PARAM commands, which populate `TW_Event` records in the driver event ring. User space can retrieve those events through ioctls.

## Risks

The character-device open path indexes `twa_device_extension_list` by minor and notes that open races with remove. The global character device is unregistered per remove, so multi-controller lifetimes require care around `twa_device_extension_count` and minor indexing.

The ioctl firmware pass-through path accepts user-provided firmware command packets, remaps their SGL to coherent DMA memory, and waits up to 60 seconds. Mistakes in buffer length validation, request id lifetime, or timeout/reset ordering can cause data corruption or hung management commands.

Interrupt handling is tightly coupled to request-state transitions. A stale or duplicate response id can lead to disabled interrupts, leaked request ids, or incorrectly completed SCSI commands. The code contains explicit state checks, but shared IRQs and reset races remain sensitive.

DMA address handling has multiple paths for 32-bit, 64-bit, and newer large queue registers. Alignment checks exist for SGL entries, but the fallback generic buffer path and single-SGL residual handling are special cases that need regression coverage.

Power-management resume reinitializes the controller and re-requests IRQs. The ordering of MSI enablement relative to `request_irq` is subtle and depends on the `TW_USING_MSI` flag preserved from probe.

## Test and Build Signals

Build signals include successful compilation as a kernel SCSI PCI driver with `3w-9xxx.h`, no missing SCSI host template fields, and no type errors around `enum scsi_qc_status`, DMA address width, sysfs attributes, and `SIMPLE_DEV_PM_OPS`.

Runtime smoke signals are probe messages showing controller discovery, firmware/BIOS/port reporting, successful `scsi_add_host`, successful IRQ registration, SCSI scan completion, and optional character-device registration. Sysfs `stats` should show command, SGL, sector, reset, and AEN counters changing under load.

Functional validation should cover READ/WRITE CDBs, inquiry and capacity through normal SCSI discovery, ioctl firmware pass-through completion, event retrieval ioctls, forced command queue full pending behavior, SCSI error-handler reset, ioctl timeout reset, remove/shutdown, and suspend/resume.
