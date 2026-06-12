# Research: sources/linux/drivers/scsi/BusLogic.h

## Purpose

`BusLogic.h` defines the register interface, firmware command protocol, mailbox formats, CCB layout, adapter state, driver options, target statistics, FlashPoint bridge structures, inline hardware helpers, and internal prototypes for the BusLogic SCSI driver. It is the main contract between `BusLogic.c`, the BusLogic MultiMaster firmware interface, and the FlashPoint SCCB manager.

The header is hardware-ABI-heavy: many structures are packed or bitfield-based because they mirror firmware replies, command requests, mailboxes, local RAM data, and CCB layouts.

## Important APIs and Data Structures

- Driver limits include `BLOGIC_MAX_ADAPTERS`, `BLOGIC_MAXDEV`, `BLOGIC_SG_LIMIT`, maximum/default tagged and untagged queue depths, bus settle time, maximum mailbox count, CCB allocation group size, and message buffer sizes.
- Message helpers define `blogic_announce`, `blogic_info`, `blogic_notice`, `blogic_warn`, and `blogic_err` in terms of `blogic_msg()`.
- Adapter classification uses `enum blogic_adapter_type`, `enum blogic_adapter_bus_type`, address-count tables, bus-name tables, and type-test macros for MultiMaster versus FlashPoint.
- Register unions define control, status, interrupt, and geometry register bit layouts. Inline helpers perform bus reset, interrupt reset, soft reset, hard reset, status/data/interrupt/geometry reads, command parameter writes, and mailbox execution.
- `enum blogic_opcode` lists host-adapter management commands, including mailbox initialization/execution, inquiries, setup reads, strict round-robin, local RAM fetch/store, CCB format selection, Flash loading, and SCAM data.
- Firmware reply/request structures include board id, configuration, setup info, extended mailbox request, PCI adapter info, extended setup, local RAM fetch, AutoSCSI data, and BIOS drive map entries.
- Mailbox and CCB protocol structures include `struct blogic_outbox`, `struct blogic_inbox`, `enum blogic_action`, `enum blogic_cmplt_code`, `enum blogic_ccb_opcode`, `enum blogic_datadir`, adapter status, target status, queue tag values, `struct blogic_sg_seg`, and `struct blogic_ccb`.
- `struct blogic_adapter` is the central per-host state. It stores SCSI/PCI handles, adapter type and addresses, model/firmware strings, capability flags, queue/mailbox/CCB counts, per-target masks and queue depths, mailbox pointers, CCB lists, target flags, active command counts, reset timestamps, target statistics, FlashPoint state, proc message buffer, and DMA handles.
- `struct blogic_drvr_options`, `struct blogic_probe_options`, and `struct blogic_global_options` represent parsed command-line/module configuration.
- Internal prototypes expose the functions implemented in `BusLogic.c`, including queueing, disk geometry, device configuration, interrupt handling, reset, message printing, and setup parsing.

## Control Flow

The header supports the implementation's lifecycle. Probe code fills `struct blogic_probeinfo`, allocates `struct blogic_adapter`, and uses register helpers to validate and reset hardware. Configuration code sends `enum blogic_opcode` commands and parses reply structures into adapter fields. Initialization code allocates mailbox memory described by `struct blogic_outbox` and `struct blogic_inbox`, allocates CCBs with embedded SG lists, and stores all runtime pointers in `struct blogic_adapter`.

During command submission, `BusLogic.c` allocates a `struct blogic_ccb`, fills target, LUN, CDB, data direction, SG list, sense DMA, and tag fields, then either places the CCB DMA address into an outgoing mailbox or hands it to FlashPoint. During completion, incoming mailboxes or FlashPoint callbacks provide completion codes and status values that are translated into SCSI results.

Statistics and proc reporting use `struct blogic_tgt_stats`, `blogic_byte_count`, and helper functions such as `blogic_inc_count()`, `blogic_addcount()`, and `blogic_incszbucket()`.

## Dependencies

- Uses Linux kernel types and services expected to be included by `BusLogic.c`: PCI devices, SCSI hosts/devices/commands, DMA addresses, I/O port helpers, delays, list heads, jiffies, seq files, and block disk types.
- Relies on `PACKED` for firmware ABI structures and GCC packed attributes.
- Uses `outb()` and `inb()` for register access.
- The FlashPoint path depends on `struct fpoint_info` and SCCB manager functions compiled into `BusLogic.c`.
- The prototypes rely on SCSI core types such as `struct Scsi_Host`, `struct scsi_cmnd`, `struct scsi_device`, and `struct queue_limits`.

## Integration Points

- `BusLogic.c` includes this header for all hardware constants, adapter state, and prototypes.
- MultiMaster firmware integration is represented by opcodes, reply layouts, register bitfields, mailbox structures, and CCB formats.
- FlashPoint integration is represented by `struct fpoint_info`, FlashPoint-specific fields inside `struct blogic_ccb`, and adapter fields `fpinfo` and `cardhandle`.
- Linux SCSI integration is represented in prototypes and `struct blogic_adapter.scsi_host`, per-command `struct scsi_cmnd *command`, queue-depth data, and BIOS geometry helper structures.
- PCI/resource integration uses `struct pci_dev *`, PCI address storage, adapter bus/device numbers, IRQ channel, and I/O address ranges.

## Risks

- Bitfield layout and packed structures are compiler- and ABI-sensitive. These structures must match hardware and firmware byte layouts exactly.
- Several arrays are sized by `BLOGIC_MAXDEV`, while narrow adapters support 8 targets and wide adapters support 16. Loops must use the adapter's `maxdev` correctly.
- CCBs embed a maximum SG list of 128 segments, so changes to `BLOGIC_SG_LIMIT` affect CCB size, coherent allocation grouping, and firmware limits.
- `struct blogic_adapter` mixes persistent configuration, live interrupt state, DMA resources, target state, and reporting buffers. Initialization and teardown must keep partial-failure paths consistent.
- The helper `blogic_delay()` uses millisecond busy-style delays through `mdelay(1000 * seconds)`, which is expensive and only appropriate for rare reset/probe paths.
- `virt_to_32bit_virt()` and several 32-bit CCB/mailbox fields assume the firmware-visible addresses fit in 32 bits or are explicitly DMA-mapped to suitable ranges.
- The message buffer has fixed size, and `blogic_msg()` appends configuration text into it, so formatting changes need to preserve bounds assumptions in the implementation.

## Test and Build Signals

- Header build signals include successful compilation of `BusLogic.c` with all packed structures, bitfields, and prototypes matching their implementations.
- ABI validation should check sizes and offsets of `struct blogic_ccb`, mailbox structures, and firmware reply structures against the BusLogic/FlashPoint expectations.
- Runtime validation should cover register helper behavior, command opcode round trips, mailbox initialization, CCB allocation/freeing, per-target queue-depth setup, and FlashPoint versus MultiMaster type branches.
- `/proc/scsi/BusLogic` output should confirm message buffer population and target statistics fields are updated consistently.
