# Research: sources/linux/drivers/scsi/3w-xxxx.c

## Purpose

`3w-xxxx.c` is the older Linux SCSI low-level driver for 3ware Escalade-style storage controllers, including 1000 and 7000 series PCI devices. It registers a PCI driver named `3w-xxxx`, exposes logical units through the SCSI mid-layer, emulates or translates selected SCSI commands into older 3ware firmware commands, handles controller interrupts and AENs, and provides a privileged `twe` character-device ioctl interface for AEN listening and raw command packet submission.

## Important APIs and Data Structures

The file uses Linux PCI, DMA, interrupt, mutex, wait-queue, user-copy, and SCSI mid-layer APIs. Important external calls include `pci_enable_device`, `dma_set_mask_and_coherent`, `scsi_host_alloc`, `scsi_add_host`, `request_irq`, `scsi_scan_host`, `register_chrdev`, `scsi_dma_map`, `scsi_dma_unmap`, `wait_event_timeout`, `copy_from_user`, and `copy_to_user`.

Important driver functions include `tw_probe`, `tw_remove`, `tw_interrupt`, `tw_scsi_queue_lck`, `tw_post_command_packet`, `tw_reset_sequence`, `tw_reset_device_extension`, `tw_chrdev_ioctl`, `tw_aen_read_queue`, `tw_aen_complete`, `tw_aen_drain_queue`, `tw_initconnection`, `tw_setfeature`, and the SCSI opcode handlers `tw_scsiop_inquiry`, `tw_scsiop_mode_sense`, `tw_scsiop_read_capacity`, `tw_scsiop_read_write`, `tw_scsiop_request_sense`, `tw_scsiop_synchronize_cache`, and `tw_scsiop_test_unit_ready`.

The central state object is `TW_Device_Extension`, defined in `3w-xxxx.h` and allocated as SCSI host private data. It stores controller I/O base, coherent command-packet memory, alignment/generic buffers, SCSI command pointers, free and pending request queues, AEN ring state, unit presence flags, ioctl wait state, counters, flags, host pointer, and PCI device pointer.

The firmware-facing data structures referenced in this file include `TW_Command`, `TW_Param`, `TW_Response_Queue`, `TW_New_Ioctl`, `TW_Passthru`, and sector-sized DMA buffers. Unlike the newer drivers, this file directly implements several SCSI opcodes instead of passing all CDBs through an execute-SCSI firmware opcode.

## Control Flow

Module initialization registers `tw_driver` with the PCI core. Probe enables the PCI device, sets bus mastering and a 32-bit DMA mask, allocates the SCSI host, initializes command and alignment DMA memory, requests PCI I/O regions, records BAR 0 I/O base, disables interrupts, runs `tw_reset_sequence`, configures SCSI host limits, registers the host, requests the IRQ, stores the extension in a global minor-indexed list, enables controller interrupts, scans the host, and registers the `twe` character device.

SCSI queueing enters through `tw_scsi_queue_lck`. The driver allocates a request id, stores the SCSI command, and dispatches by opcode. READ/WRITE commands are translated into `TW_OP_READ` or `TW_OP_WRITE` packets with LBA, sector count, unit id, flags, and mapped scatter-gather entries. INQUIRY, TEST_UNIT_READY, READ_CAPACITY, and MODE_SENSE issue GET_PARAM firmware commands and complete later by synthesizing SCSI response buffers. REQUEST_SENSE is completed immediately with fixed-format no-sense data but returns `DID_ERROR`; SYNCHRONIZE_CACHE maps to a firmware flush-cache command. Unsupported opcodes complete as errors rather than being passed through.

Command posting checks status bits and either writes the command packet physical address to the command queue I/O register or, if the firmware queue is full, places the request on the pending queue and unmasks command interrupts.

Interrupt handling reads the status register with port I/O, ignores unrelated interrupts, bails during reset, decodes controller errors, clears host and attention interrupts, starts AEN read commands on attention interrupts, drains pending commands on command interrupts, and drains firmware responses on response interrupts. For internal AEN commands it queues AEN codes into the driver's ring. For character ioctl commands it wakes the ioctl wait queue. For SCSI commands it runs any opcode-specific completion helper, fills result status, unmaps DMA, calls `scsi_done`, updates state, and frees the request id.

Reset flow disables/masks interrupts, marks `TW_IN_RESET`, completes active SCSI commands with `DID_RESET`, reinitializes queues and counters, runs `tw_reset_sequence`, enables interrupts, clears reset state, and releases any ioctl waiter state. The reset sequence soft-resets the board, drains AENs, checks controller errors, initializes the firmware connection, and tries to set the clean-shutdown feature.

Character-device ioctl handling is serialized by a global mutex plus the per-device `ioctl_lock`. It supports `TW_OP_NOP`, `TW_OP_AEN_LISTEN`, and `TW_CMD_PACKET_WITH_DATA`. The raw command path allocates coherent memory for the ioctl payload, rewrites the first SGL entry to point at the coherent data buffer, posts the command, waits up to 60 seconds for interrupt completion, resets on timeout, copies the firmware command response back, and frees the coherent buffer.

Remove removes the SCSI host, unregisters `twe`, shuts down the card through `initconnection`, releases PCI regions, frees coherent allocations, drops the SCSI host, disables PCI, and decrements the global device count. There are no suspend/resume callbacks in this older driver.

## Dependencies

This file depends on `3w-xxxx.h` for register macros, opcodes, request states, ioctl constants, firmware structures, AEN strings, controller ids, queue limits, and `TW_Device_Extension`.

Kernel dependencies include SCSI mid-layer command queueing and error handling, coherent DMA allocation, PCI I/O-region management, port I/O helpers `inl`/`outl`, shared IRQ handling, wait queues, mutexes, and privileged user-copy ioctl handling.

Hardware dependencies are the older 3ware command and response queue register interface, 32-bit DMA addressing, firmware GET_PARAM tables, AEN queue behavior, and firmware command set including READ, WRITE, FLUSH_CACHE, INIT_CONNECTION, SET_PARAM, and raw pass-through command forms.

## Integration Points

SCSI integration is through `driver_template`, which provides queuecommand, host reset, BIOS geometry, queue-depth changes, device configuration, host statistics group, and queue limits. The driver reports emulated logical disks and disables WRITE SAME through host template flags.

PCI integration is through `tw_pci_tbl`, matching `PCI_DEVICE_ID_3WARE_1000` and `PCI_DEVICE_ID_3WARE_7000`, and the `tw_driver` probe/remove/shutdown callbacks.

Character-device integration registers `twe` and exposes legacy management ioctls. AEN integration uses attention interrupts, GET_PARAM reads from the AEN table, an internal AEN ring, and `TW_OP_AEN_LISTEN` to deliver events to user space.

The sysfs `stats` host attribute reports posted/pending commands, SGL lengths, sector counts, reset count, and AEN count.

## Risks

The driver uses global minor-indexed state for the `twe` character device and comments that open races with remove. Multi-controller removal and minor reuse can therefore affect ioctl lifetime safety.

The older command path hand-translates several SCSI opcodes and synthesizes SCSI data buffers. Any mismatch with SCSI expectations around INQUIRY, MODE_SENSE, READ_CAPACITY, REQUEST_SENSE, or residual handling can break discovery and error recovery.

Raw ioctl command submission rewrites SGL fields based on user-provided command packet SGL offset. Incorrect validation or unexpected firmware command formats can lead to malformed DMA operations.

The request-state machine is shared between normal SCSI I/O, pending queue retries, AEN reads, and ioctl commands. Interrupts, reset, and timeout paths all modify state, making lock ordering and completion ownership critical.

The driver is limited to a 32-bit DMA mask and port-I/O register access. It is less flexible than the newer MMIO drivers and depends on older controller behavior.

## Test and Build Signals

Build signals include successful compilation with `3w-xxxx.h`, SCSI host template compatibility, valid ioctl file operations including `compat_ioctl`, and no type errors around DMA addresses, port I/O register macros, or SCSI command completion.

Runtime probe signals include controller discovery logging, successful reset and initconnection, successful clean-shutdown feature setup where supported, IRQ registration, SCSI scan completion, `twe` registration, and a working `stats` sysfs attribute.

Functional validation should cover SCSI discovery via INQUIRY, TEST_UNIT_READY, and READ_CAPACITY; READ/WRITE data paths with scatter-gather DMA; MODE_SENSE cache-page synthesis; SYNCHRONIZE_CACHE; AEN drain and listen; raw ioctl command completion and timeout reset; SCSI error-handler reset; and clean remove/shutdown.
