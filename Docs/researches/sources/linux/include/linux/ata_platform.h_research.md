# Research: sources/linux/include/linux/ata_platform.h

## Purpose
This header declares small platform-data and probe interfaces for platform PATA/SATA support.

## Important APIs and Data Structures
`struct pata_platform_info` contains `ioport_shift`, allowing platform ports with spacing larger than the standard one-byte ATA register stride. `__pata_platform_probe()` is the lower-level probe helper that accepts device, I/O/control/IRQ resources, port shift, PIO mask, SCSI host template, and a 16-bit access flag. `struct mv_sata_platform_data` stores the number of Marvell SATA ports.

## Control Flow
Platform drivers collect resources and call `__pata_platform_probe()` with the required geometry and host template. Marvell SATA users pass static platform data describing port count.

## Dependencies
The file forward declares `struct scsi_host_template` but relies on `struct device`, `struct resource`, and `bool` being visible from normal include context. It integrates with libata, platform device resources, and SCSI host templates.

## Integration Points
This header connects platform bus ATA devices to libata probing and legacy board files or platform data. The Marvell structure supports board-specific SATA port enumeration.

## Risks
Incorrect `ioport_shift` or resource ranges can make register access target the wrong addresses. The PIO mask and 16-bit flag must match hardware wiring. The helper is prefixed with double underscore, suggesting it is a lower-level internal-ish entry point that wrappers should use carefully.

## Test and Build Signals
Build signals include platform PATA and Marvell SATA users compiling. Runtime tests should verify resource mapping, IRQ handling, correct ATA register spacing, PIO mode selection, and detection of all configured SATA ports.
