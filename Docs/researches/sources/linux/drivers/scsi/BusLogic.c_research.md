# Research: sources/linux/drivers/scsi/BusLogic.c

## Purpose

`BusLogic.c` implements the Linux SCSI host adapter driver for BusLogic MultiMaster and FlashPoint adapters. It probes configured and discovered I/O regions, identifies adapter models and firmware capabilities, initializes mailbox or FlashPoint command paths, registers `Scsi_Host` instances, queues SCSI commands through BusLogic CCBs, handles interrupts and completions, reports `/proc/scsi/BusLogic` statistics, parses `BusLogic=` options, and tears adapters down at module exit.

The file supports two related hardware families. MultiMaster adapters use I/O registers plus outgoing/incoming mailboxes. FlashPoint adapters are integrated through the included FlashPoint SCCB manager and callback-based CCB completions.

## Important APIs and Data Structures

- `blogic_template` is the SCSI host template. It provides `.queuecommand`, `.sdev_configure`, `.bios_param`, `.eh_host_reset_handler`, `.info`, `.write_info`, and `.show_info`.
- `blogic_init()` is the module init path that builds the probe list, probes adapters, allocates hosts, reads configuration, acquires resources, allocates CCBs, initializes adapters, performs target inquiry, calls `scsi_add_host()`, and scans the host.
- `blogic_deladapter()` and `blogic_exit()` remove SCSI hosts, release FlashPoint state, free CCBs, release IRQ/DMA/mailbox resources, release I/O regions, and drop host references.
- `blogic_cmd()` sends host-adapter management opcodes during detection/configuration, with polling, timeout handling, reply collection, and command-invalid recovery.
- `blogic_alloc_ccb()`, `blogic_dealloc_ccb()`, and `blogic_create_addlccbs()` manage DMA-coherent command control blocks.
- `blogic_qcmd_lck()` maps a SCSI command into a `struct blogic_ccb`, builds SG descriptors, sets data direction, sense buffer DMA, tag state, and starts it via a MultiMaster mailbox or FlashPoint SCCB call.
- `blogic_inthandler()` handles MultiMaster and FlashPoint interrupts, scans incoming mailboxes or calls FlashPoint interrupt handling, processes completed CCBs, and triggers adapter resets for external reset or internal errors.
- `blogic_process_ccbs()` translates completed CCB state into SCSI command results, updates target statistics, learns target tag/wide support from INQUIRY data, frees CCBs, and calls `scsi_done()`.
- `blogic_resetadapter()` performs hardware reset, reinitializes the adapter, deallocates active CCBs, and updates reset timestamps.
- `blogic_parseopts()` handles kernel/module options for probing, queue depths, tagged queuing, bus settle time, target inquiry inhibition, and tracing.

## Control Flow

Initialization begins in `blogic_init()`. After optional command-line parsing, the driver allocates a probe-info list and prototype adapter, populates probe candidates, and iterates them. For each candidate it requests the I/O region, probes the hardware, hard-resets it, checks that it is a genuine BusLogic adapter, allocates a `Scsi_Host`, copies adapter state into host private data, and adds it to `blogic_host_list`.

The deeper setup sequence is `blogic_rdconfig()`, `blogic_reportconfig()`, `blogic_getres()`, `blogic_create_initccbs()`, `blogic_initadapter()`, and `blogic_inquiry()`. MultiMaster configuration is read through `blogic_cmd()` inquiries for board id, setup, extended setup, model, firmware, PCI info, and AutoSCSI local RAM. FlashPoint configuration comes from the FlashPoint SCCB manager. `blogic_initadapter()` initializes mailbox rings for MultiMaster, enables strict round-robin if supported, sets extended LUN CCB format when available, and resets per-target active state. If all setup succeeds, the driver re-registers the I/O region under the full model name, fills the SCSI host fields, adds the host, and starts SCSI scanning.

Command submission enters `blogic_qcmd_lck()`. The driver allocates a CCB, maps the command's SG list, fills either an initiator CCB or an SG CCB, sets BusLogic data direction from the SCSI opcode, initializes target/lun/tag/sense fields, optionally enables tagged queuing after enough post-reset commands and no active commands remain, maps the sense buffer, and starts the CCB. MultiMaster commands are written to an outgoing mailbox with `blogic_write_outbox()`, which executes the mailbox command. FlashPoint commands call `FlashPoint_StartCCB()`.

Completion is interrupt driven. For MultiMaster, `blogic_inthandler()` validates and acknowledges the interrupt, records external reset or command-complete flags, and scans incoming mailboxes into the completed CCB queue. For FlashPoint, it queries and handles SCCB-manager interrupts. `blogic_process_ccbs()` then drains completed CCBs, handles bus-device-reset CCBs specially, translates adapter and target status into Linux SCSI results, updates statistics, learns INQUIRY capabilities, unmaps DMA, frees CCBs, and calls `scsi_done()`.

Error handling primarily exposes host reset through `blogic_hostreset()`, which calls `blogic_resetadapter()`. There is an abort implementation inside `#if 0`, but it is not active in the host template.

## Dependencies

- Includes core Linux module, init, interrupt, PCI, DMA, I/O port, delay, spinlock, jiffies, slab, block, and partition headers.
- Includes SCSI core headers for commands, devices, hosts, tagged command queueing, and BIOS geometry helpers.
- Includes `BusLogic.h` for all register, command, mailbox, CCB, adapter, and option definitions.
- Includes `FlashPoint.c` directly for FlashPoint SCCB manager functions such as `FlashPoint_ProbeHostAdapter`, `FlashPoint_HardwareResetHostAdapter`, `FlashPoint_StartCCB`, `FlashPoint_HandleInterrupt`, and release/abort helpers.
- Uses PCI IDs through `blogic_pci_tbl` and standard PCI vendor/device constants.
- Uses low-level port I/O through inline helpers from `BusLogic.h`.

## Integration Points

- SCSI midlayer integration is through `blogic_template`, `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_done()`, `scsi_dma_map()`, queue depth changes, and host reset callbacks.
- Hardware integration for MultiMaster is through I/O registers, command opcodes, outgoing/incoming mailbox rings, and adapter management commands.
- Hardware integration for FlashPoint is through the SCCB manager included in the compilation unit.
- PCI/probe integration is through the probe-info list, PCI device references in `struct blogic_adapter`, and `MODULE_DEVICE_TABLE`.
- `/proc/scsi/BusLogic` integration is through `.write_info` and `.show_info`, exposing configuration text, transfer statistics, and error-recovery counters.
- Kernel command-line integration is through `__setup("BusLogic=", blogic_setup)` and the module parameter `BusLogic`.

## Risks

- The driver includes `FlashPoint.c` directly, so compile-time coupling and symbol scope are tighter than normal object-level integration.
- Many configuration paths depend on firmware version string comparisons. Incorrect model or firmware parsing can enable unsupported tagged queuing, mailbox counts, extended LUNs, or strict round-robin behavior.
- MultiMaster mailbox updates are shared with asynchronous hardware; write ordering of CCB pointer before action code is critical.
- DMA handling is mixed across command SG mapping, coherent CCB allocation, mailbox allocation, and separate sense-buffer mapping. Failure paths must unmap exactly what was mapped.
- `blogic_qcmd_lck()` temporarily drops the host lock while waiting for CCB/mailbox availability, then reacquires it. This makes correctness depend on SCSI lock expectations and adapter state remaining valid.
- `blogic_inbox_to_ccb()` linearly searches all CCBs for a DMA address, which is inefficient and relies on uncorrupted CCB lists.
- Host reset deallocates active CCBs but does not directly complete the associated SCSI commands in the shown reset path, so recovery depends on midlayer reset semantics.
- The inactive abort code indicates incomplete or intentionally disabled abort support.

## Test and Build Signals

- Build coverage should compile both MultiMaster and FlashPoint configurations, including the direct `FlashPoint.c` include and the PCI ID table.
- Probe-time runtime signals include successful I/O region request, probe validation, hard reset, configuration reads, IRQ acquisition, CCB allocation, mailbox initialization, `scsi_add_host()`, and SCSI scan.
- Command-path signals include SG and non-SG I/O, READ/WRITE statistics, sense buffer DMA mapping, tagged queue activation, MultiMaster mailbox starts, and FlashPoint SCCB starts.
- Interrupt-path tests should exercise incoming mailbox completions, command-complete management interrupts, external bus reset, FlashPoint internal error, and completed CCB draining.
- `/proc/scsi/BusLogic` should show model/configuration text, queue depth, allocated CCBs, per-target transfer counters, and reset/error counters; writing to the proc entry resets statistics.
