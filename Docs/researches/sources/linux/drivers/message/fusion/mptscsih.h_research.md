# Research: sources/linux/drivers/message/fusion/mptscsih.h

## Purpose

This header is the public common-SCSI contract for Fusion MPT protocol drivers. It defines scan/domain-validation status bits, internal-command flags, queue-depth defaults, default driver setup constants, the `INTERNAL_CMD` request descriptor, and prototypes for the shared SCSI lifecycle, queueing, error-handling, RAID, reset, and sysfs helper functions implemented in `mptscsih.c`.

## Important APIs/Data Structures

- Scan/domain-validation result bits: `MPT_SCANDV_GOOD`, `MPT_SCANDV_DID_RESET`, `MPT_SCANDV_SENSE`, `MPT_SCANDV_SOME_ERROR`, `MPT_SCANDV_SELECTION_TIMEOUT`, `MPT_SCANDV_ISSUE_SENSE`, `MPT_SCANDV_FALLBACK`, and `MPT_SCANDV_BUSY`.
- Internal command flags: `MPT_ICFLAG_BUF_CAP`, `MPT_ICFLAG_ECHO`, `MPT_ICFLAG_EBOS`, `MPT_ICFLAG_PHYS_DISK`, `MPT_ICFLAG_TAGGED_CMD`, `MPT_ICFLAG_DID_RESET`, and `MPT_ICFLAG_RESERVED`.
- Queue and transfer defaults: `MPT_SCSI_CMD_PER_DEV_HIGH`, `MPT_SCSI_CMD_PER_DEV_LOW`, `MPT_SCSI_CMD_PER_LUN`, and `MPT_SCSI_MAX_SECTORS`.
- Default setup constants: `MPTSCSIH_DOMAIN_VALIDATION`, `MPTSCSIH_MAX_WIDTH`, `MPTSCSIH_MIN_SYNC`, `MPTSCSIH_SAF_TE`, and `MPTSCSIH_PT_CLEAR`.
- `typedef struct _internal_cmd INTERNAL_CMD` describes driver-generated SCSI commands with data pointer/DMA address, transfer size, opcode, channel/id/LUN, flags, and physical-disk number.
- Function prototypes expose common remove/shutdown/power-management, proc/show-info, queuecommand, task management, SCSI device lifecycle, error recovery, BIOS geometry, completions, events, IOC reset, queue-depth changes, RAID helpers, host attribute groups, lookup access, and running-command flush.

## Control Flow

- Protocol-specific drivers include this header and wire its functions into their host templates and MPT callback registration.
- SCSI commands flow from a protocol driver's `queuecommand` implementation into `mptscsih_qcmd()`, then complete through `mptscsih_io_done()`.
- Error handling flows from SCSI midlayer callbacks into `mptscsih_abort()`, `mptscsih_dev_reset()`, `mptscsih_bus_reset()`, or `mptscsih_host_reset()`, with shared task-management issuance through `mptscsih_IssueTaskMgmt()`.
- Driver-generated scan, validation, cache-sync, and RAID physical-disk commands are represented by `INTERNAL_CMD` and interpreted by the implementation in `mptscsih.c`.
- Adapter reset and event notifications flow through `mptscsih_ioc_reset()` and `mptscsih_event_process()`, with protocol drivers optionally layering additional reset/event behavior around them.

## Dependencies

- The prototypes assume prior visibility of kernel types including `struct pci_dev`, `pm_message_t`, `struct seq_file`, `struct Scsi_Host`, `struct scsi_cmnd`, `struct scsi_device`, `struct gendisk`, `sector_t`, `struct queue_limits`, and `struct attribute_group`.
- Fusion MPT types such as `MPT_ADAPTER`, `MPT_SCSI_HOST`, and `MPT_FRAME_HDR` must be declared by the base driver headers before or with this header.
- Linux SCSI result, command, and device abstractions are required by almost every exported API.

## Integration Points

- `mptsas.c` consumes this header directly for common SCSI queueing, configuration, error recovery, RAID helpers, host attributes, and reset/event callbacks.
- Other Fusion protocol drivers can share the same API surface while providing their own transport-specific target allocation and discovery logic.
- `mptscsih_host_attr_groups` integrates with `struct scsi_host_template.shost_groups` to expose common adapter attributes.
- `mptscsih_get_scsi_lookup()` and `mptscsih_flush_running_cmds()` expose adapter command-tracking internals to protocol-specific reset/hotplug paths.

## Risks

- This header is a cross-module ABI inside the driver family. Prototype or semantic drift breaks protocol drivers even when `mptscsih.c` still builds.
- Constants such as queue depths, maximum sectors, and default setup values affect runtime behavior in multiple protocol drivers, so changes may have broader impact than the header size suggests.
- `INTERNAL_CMD` combines SCSI opcode details with firmware physical-disk addressing. Incorrect flags can send a command to a hidden RAID physical disk path instead of a normal SCSI target.
- Conditional power-management prototypes depend on `CONFIG_PM`; users must guard calls consistently.

## Test/Build Signals

- Build signal: protocol drivers including this header should compile and link against all exported `mptscsih_*` symbols.
- Configuration signal: host templates should accept `mptscsih_host_attr_groups`, queuecommand, device lifecycle, error handler, and queue-depth callbacks without type mismatches.
- Runtime signal: queue-depth defaults, max-sector limits, internal command flags, and scan result bits should match the behavior observed from `mptscsih.c` command, validation, and error-recovery paths.
