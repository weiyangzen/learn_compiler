# Research: sources/linux/drivers/scsi/hpsa_cmd.h

## Purpose
`hpsa_cmd.h` defines the hardware command, response, configuration, discovery, RAID map, I/O accelerator, and BMIC data formats used by the HP Smart Array SAS driver. It is the protocol contract between the hpsa driver, Smart Array firmware, and the Linux SCSI midlayer code that translates SCSI commands into controller command lists.

Most structures in this file are packed or explicitly aligned because they are consumed by firmware over DMA or read directly from controller-provided data.

## Important APIs/Data Structures
Command status and task-management constants include `CMD_SUCCESS`, `CMD_TARGET_STATUS`, `CMD_*` error values, `CMD_CTLR_LOCKUP`, CISS TMF status values, SCSI unit-attention ASC/ASCQ values, transfer directions, task attributes, command/message types, reset types, and task-management function identifiers.

Discovery and addressing structures include `union SCSI3Addr`, `struct PhysDevAddr`, `struct LogDevAddr`, `union LUNAddr`, `struct ReportLUNdata`, `struct ext_report_lun_entry`, and `struct ReportExtendedLUNdata`. Helper macros decode masked devices, BMIC bus, target, and drive numbers from extended LUN entries.

The main command format is `struct CommandList`, composed from `struct CommandListHeader`, `struct RequestBlock`, `struct ErrDescriptor`, and an embedded `SGDescriptor` array. It also carries driver-private fields such as bus address, error-info pointer, controller pointer, command type, command index, completion waiter, SCSI command pointer, work item, physical disk pointer for I/O accelerator paths, retry state, device pointer, and final `atomic_t refcount`.

Error and scatter-gather formats are `struct ErrorInfo`, `union MoreErrInfo`, `struct SGDescriptor`, and constants such as `SG_ENTRIES_IN_CMD`, `HPSA_SG_CHAIN`, and `HPSA_SG_LAST`.

I/O accelerator mode 1 uses `struct io_accel1_cmd` and its control, host-context, SG offset, CDB length, and bus-address command-type constants. I/O accelerator mode 2 uses `struct io_accel2_cmd`, `struct ioaccel2_sg_element`, `struct io_accel2_scsi_response`, and `struct hpsa_tmf_struct`.

Configuration and transport structures include `struct CfgTable`, `struct HostWrite`, `struct TransTable_struct`, `struct hpsa_pci_info`, transport mode bits, driver/firmware support bits, reply queue layout fields, and maximum reply queue constants.

RAID/offload structures include `struct raid_map_data`, `struct raid_map_disk_data`, `RAID_MAP_MAX_ENTRIES`, and encryption/dek fields. BMIC structures include `struct bmic_identify_controller`, `struct bmic_identify_physical_device`, `struct bmic_sense_subsystem_info`, and `struct bmic_sense_storage_box_params`, along with many BMIC command and failure reason constants.

## Control Flow
This header has no executable runtime flow, but it defines the data path used by executable code. A normal command is built by filling a `CommandList` header, LUN address, request block CDB/type/attribute/direction, error descriptor, and scatter-gather descriptors; the controller later writes completion status into the associated error information.

Discovery flow uses `HPSA_REPORT_LOG`, `HPSA_REPORT_PHYS`, `HPSA_REPORT_PHYS_EXTENDED`, and report-LUN structures to enumerate logical and physical devices. VPD and BMIC constants guide follow-up inquiry, logical-volume status, controller identification, physical-drive identification, and storage-box queries.

I/O accelerator flow uses the RAID map to translate logical volume offsets to physical disks, then sends either `io_accel1_cmd` or `io_accel2_cmd` records directly to an accelerated path. Mode 2 response flow is expressed through `io_accel2_scsi_response`, which carries service response, SCSI status, data-present state, residual count, and sense data.

Configuration flow uses `CfgTable` and `TransTable_struct` to discover supported transports, activate simple/performant/I/O accelerator modes, configure block fetch entries, and map reply queues.

## Dependencies
The file includes `<linux/compiler.h>`, `<linux/build_bug.h>`, and `<linux/stddef.h>`. It depends on standard kernel integer/endian types, packed/aligned attributes, `atomic_t`, `struct completion`, `struct scsi_cmnd`, `struct work_struct`, and the forward declaration of `struct ctlr_info`.

It is paired with `sources/linux/drivers/scsi/hpsa.h`, which consumes `CommandList`, configuration tables, error structures, I/O accelerator command pools, RAID map data, and maximum device/reply queue constants.

## Integration Points
`struct CommandList` is the primary integration point between the hpsa SCSI command path and controller firmware. It combines the firmware-visible command layout with driver-private tracking fields, so command allocation, DMA mapping, submission, completion, retry, and cleanup all converge on this object.

`struct CfgTable` and `struct TransTable_struct` integrate with controller initialization and interrupt/completion setup. The fields decide whether the driver can use simple mode, performant mode, directed MSI-X, short tags, or I/O accelerator modes.

Report-LUN, VPD, RAID map, and BMIC structures integrate with discovery, queue-depth selection, physical-device inventory, SAS/enclosure metadata, logical-volume status, encryption state, offload eligibility, and health reporting.

The final `static_assert` on `CommandList.refcount` is a build-time integration guard with architecture atomic-alignment requirements.

## Risks
Most structures are firmware ABI. Reordering fields, changing packing, changing alignment, or using host-endian access where little-endian fields are expected can break DMA communication with the controller.

`struct CommandList` must remain 128-byte aligned and must keep `refcount` aligned for architectures that do not support unaligned atomics. The local static assertion protects one part of this contract, but changes to packing or layout remain high risk.

Scatter-gather and I/O accelerator limits are hard-coded in command layouts. Exceeding `SG_ENTRIES_IN_CMD`, `IOACCEL1_MAXSGENTRIES`, or `IOACCEL2_MAXSGENTRIES` requires chain handling or must be rejected before firmware submission.

Device limits such as `HPSA_MAX_LUN`, `HPSA_MAX_PHYS_LUN`, and `HPSA_MAX_DEVICES` size large report buffers and controller arrays. Increasing them can have memory-footprint and DMA-buffer consequences.

BMIC identify structures contain long hardware-defined regions and feature flags for drive wear, authentication, link rates, encryption, and enclosure metadata. Misinterpreting these fields can lead to incorrect device health or offload decisions.

## Test/Build Signals
Compile-time signals include successful static assertion for `CommandList.refcount`, no packed/alignment warnings, and successful compilation on both 32-bit and 64-bit architectures using the little-endian fields.

Runtime signals include successful logical and physical LUN reporting, correct VPD status parsing, successful command completion status decoding, accurate sense-data propagation, working scatter-gather DMA for normal and accelerated commands, and correct transport negotiation through `CfgTable`.

Feature validation should cover simple commands, task management, controller reset messages, I/O accelerator mode 1 and mode 2, RAID map retrieval, BMIC identify/sense commands, logical-volume status transitions, and error paths such as underrun, overrun, check condition, abort, timeout, and controller lockup.
