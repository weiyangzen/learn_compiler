# Research: sources/linux/include/linux/libata.h

## Purpose
`libata.h` is the central internal/public kernel header for ATA, ATAPI, SATA, PATA, and SAS-attached ATA host drivers. It defines libata core constants, device/link/port/host structures, command/taskfile state, error handling interfaces, SCSI translation hooks, power-management helpers, SATA SCR/link helpers, and driver-facing operation tables.

## Important APIs/Data Structures
Core structures include `struct ata_taskfile`, `struct ata_ioports`, `struct ata_host`, `struct ata_queued_cmd`, `struct ata_device`, `struct ata_link`, `struct ata_port`, `struct ata_eh_info`, `struct ata_eh_context`, `struct ata_port_operations`, `struct ata_port_info`, and timing/ACPI helper structures. Enumerations and flags cover quirks, transfer masks, HSM states, completion errors, LPM policies, device flags, link flags, port flags, queue tags, and error-action masks. APIs include host allocation/registration/activation/detach, SCSI queue/ioctl/configuration helpers, device classification and IDENTIFY parsing, queued-command completion, mode setting, SATA SCR access and hard reset, link debounce/resume/LPM, port allocation, PCI/platform remove/suspend/resume, ACPI STM/GTM helpers, error handling, logging/description helpers, and SCSI host-template macros.

## Control Flow
Low-level drivers allocate an `ata_host`, create ports, provide `ata_port_operations`, start/register/activate the host, then receive SCSI commands translated into ATA queued commands. Commands are represented by taskfiles and `ata_queued_cmd` objects, issued via port ops, completed through `ata_qc_complete()` or error-handler paths, and surfaced back to SCSI. Link/device discovery classifies devices, reads IDENTIFY data, negotiates transfer modes, and applies quirks. Error handling freezes/thaws ports, analyzes failed commands, resets links, retries or fails commands, and updates device/link state.

## Dependencies
The header depends on ATA protocol definitions, DMA mapping, scatterlists, I/O accessors, interrupts, workqueues, ACPI, CD-ROM definitions, scheduler/async helpers, and SCSI host/device/request types. Optional behavior is gated by PCI, ACPI, SATA port multiplier, SAS, and architecture nonstandard IRQ mapping support.

## Integration Points
Low-level ATA/SATA/PATA controller drivers consume this header to plug into libata. The SCSI midlayer sees libata devices through generated host templates and queue callbacks. ACPI, PCI, platform bus, SAS, power management, and sysfs device attributes all integrate through declarations here.

## Risks
This is a high-concurrency storage path: queue tags, internal commands, EH state, port freeze state, and SCSI completion must stay synchronized. Hardware quirks and transfer-mode masks can cause data corruption if misapplied. Conditional SATA/ACPI stubs return unsupported values, so drivers must handle absent capabilities. Bitfield and flag ranges are constrained by comments, for example quirk bits must fit in `u64`.

## Test/Build Signals
Build broad ATA coverage: AHCI/SATA, PATA, ATAPI, SAS-attached ATA, PCI and platform controllers, ACPI enabled/disabled, and SATA PMP enabled/disabled. Runtime signals include disk discovery, IDENTIFY parsing, DMA/PIO/NCQ I/O, error injection and reset recovery, suspend/resume, LPM policy changes, hotplug, ATAPI media commands, SCSI ioctl compatibility, and sysfs attribute behavior.
