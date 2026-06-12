# Research: sources/linux/drivers/scsi/hpsa.h

## Purpose
`hpsa.h` is the private controller-state and low-level access header for the HP Smart Array SAS SCSI driver. It defines the driver-facing representation of controllers, discovered SCSI devices, SAS topology objects, reply queues, event/reset state, and register access methods used to submit commands and collect completions.

The file also embeds the small hardware access routines for SA5, SA5B, performant, and I/O accelerator modes, making it both a data model header and the controller transport dispatch table for this driver family.

## Important APIs/Data Structures
The central data structure is `struct ctlr_info`, which stores PCI identity, MMIO mappings, command pool state, SCSI host linkage, device tables, reply queues, transport mode fields, I/O accelerator pools, workqueues, event state, abort/reset accounting, and SAS host state. Most hpsa runtime code is expected to carry this object through command allocation, submission, interrupt handling, scanning, and reset paths.

`struct access_method` is the low-level hardware operation table. Its callbacks submit a `struct CommandList`, mask/unmask interrupts, test interrupt state, and fetch one completed command value from a reply queue. Static instances such as `SA5_access`, `SA5B_access`, `SA5_performant_access`, `SA5_ioaccel_mode1_access`, and `SA5_ioaccel_mode2_access` bind board families to the correct register protocol.

`struct hpsa_scsi_dev_t` represents each visible logical or physical device. It carries SCSI addressing, inquiry identifiers, SAS address, queue depth, outstanding command counters, removal/reset flags, I/O accelerator handles, RAID map data, physical-disk pointers for offloaded logical volumes, SAS port linkage, and external-array status.

SAS topology is represented by `struct hpsa_sas_node`, `struct hpsa_sas_port`, and `struct hpsa_sas_phy`. Completion state is represented by `struct reply_queue_buffer`. Controller parameter and offline-device metadata are represented by `struct bmic_controller_parameters` and `struct offline_device_entry`.

Important constants include command reserve counts, HPSA task-management capability bits, controller event bits, reset and polling timeouts, SA5 register offsets, interrupt masks, performant-mode doorbell bits, I/O accelerator queue offsets, and bus numbering definitions for physical devices, RAID volumes, external RAID volumes, and legacy HBA mode.

## Control Flow
This header has no module entry point, but it defines the lowest-level command/control flow. Higher-level code fills a `CommandList` and dispatches through `h->access.submit_command`. The SA5 submit path writes the command bus address to the request port and, for the default path, reads a scratchpad register to flush the write.

Interrupt control flows through `h->access.set_intr_mask`. SA5 and SA5B differ in the interrupt-off bit they write to `SA5_REPLY_INTR_MASK_OFFSET`; performant mode writes `SA5_PERF_INTR_OFF`. All variants update `h->interrupts_enabled` and read back the register to flush the MMIO write.

Completion flow depends on transport mode. Simple mode reads `SA5_REPLY_PORT_OFFSET` and decrements `commands_outstanding` when the FIFO is not empty. Performant mode reads from `h->reply_queue[q]`, compares the low-bit wrap marker against the queue wrap state, advances `current_entry`, toggles wraparound at the queue boundary, and handles outbound-doorbell clearing for non-MSI/non-MSI-X interrupts. I/O accelerator mode 1 treats an unused 64-bit reply entry as empty, clears consumed slots, writes the consumer index back to hardware, and decrements outstanding command accounting.

Interrupt-pending flow also depends on mode. Simple SA5 and SA5B read `SA5_INTR_STATUS`; performant mode additionally reads outbound-doorbell status; I/O accelerator mode 1 checks a dedicated completion bit.

## Dependencies
This file includes `<scsi/scsicam.h>` and depends on Linux kernel types and infrastructure used by surrounding hpsa code: PCI devices, MMIO accessors, SCSI host/device objects, SAS transport objects, atomics, spinlocks, wait queues, workqueues, lists, DMA addresses, and delayed work.

It depends heavily on structures and constants from `sources/linux/drivers/scsi/hpsa_cmd.h`, including `struct CommandList`, `struct CfgTable`, `struct TransTable_struct`, `struct ErrorInfo`, `struct SGDescriptor`, `struct io_accel1_cmd`, `struct io_accel2_cmd`, `struct ioaccel2_sg_element`, `struct raid_map_data`, `HPSA_MAX_DEVICES`, `RAID_MAP_MAX_ENTRIES`, and `MAX_REPLY_QUEUES`.

## Integration Points
The main integration point is the hpsa implementation file that selects a `struct board_type` and copies its `access_method` into `struct ctlr_info`. Once selected, every command submission and interrupt completion path runs through this table.

`struct ctlr_info` integrates with the Linux PCI layer through `pdev`, BAR mappings, interrupts, MSI-X vectors, and DMA command pools. It integrates with the SCSI midlayer through `scsi_host`, `dev[]`, queue-depth tracking, error recovery fields, and command accounting. It integrates with SAS transport through the SAS node/port/phy structures and per-device `sas_port` pointer. It integrates with driver workqueues through monitor, rescan, event monitor, resubmit, and reset fields.

Event bits such as `RESCAN_REQUIRED_EVENT_BITS` provide the bridge between controller firmware notifications and driver rescanning. Task-management capability bits in `TMFSupportFlags` guide higher-level reset, abort, and nexus-management behavior.

## Risks
The static functions in this header directly manipulate MMIO registers. Wrong register offsets, interrupt masks, or missing readbacks can leave commands unposted, interrupts stuck, or completions invisible.

Reply queue handling is sensitive to queue size and wrap semantics. `SA5_performant_completed` compares `current_entry` against `h->max_commands`, while I/O accelerator mode 1 compares against `rq->size`; mismatched initialization can cause dropped completions or stale entries.

`struct ctlr_info` is a shared state hub with many concurrency domains: interrupt handlers, SCSI queueing, reset/error recovery, scanning, event work, and removal. Locking fields are present, but this file does not document every lock ownership rule, so consumers must preserve existing locking contracts.

The device structure mixes logical-volume state, physical-device state, I/O accelerator state, and SAS topology pointers. Code that updates discovery or removal fields must avoid stale pointers in `phys_disk[]`, `sas_port`, and the controller `dev[]` table.

Because the header contains static function definitions and static access-method objects, include patterns matter. It is intended for the driver implementation context, not as a broad public header.

## Test/Build Signals
Compile-time signals include successful inclusion with `hpsa_cmd.h`, no incomplete type errors around `CommandList` and I/O accelerator structures, and no alignment/type warnings around MMIO arithmetic or reply queue entries.

Runtime signals include successful command posting in simple, performant, and I/O accelerator modes; correct interrupt enable/disable behavior; non-empty completions decrementing `commands_outstanding`; reply queue wraparound without duplicate or missing completions; rescans triggered by the event bits; and reset/error-recovery paths honoring the timeout constants.

Hardware-facing validation should cover INTx, MSI, and MSI-X interrupt modes because performant completion explicitly changes behavior when MSI or MSI-X is enabled.
