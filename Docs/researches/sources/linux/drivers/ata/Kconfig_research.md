# Research: sources/linux/drivers/ata/Kconfig

## Purpose
This Kconfig file defines the libata subsystem configuration tree, including the top-level `ATA` menu, common capability toggles, and the individual SATA/PATA controller driver options. Within the listed work scope it also contains the `SATA_ACARD_AHCI` symbol that enables the ACard AHCI variant driver.

## Important APIs/Data Structures
- Top-level config symbols such as `ATA`, `SATA_HOST`, `PATA_TIMINGS`, `ATA_VERBOSE_ERROR`, `ATA_FORCE`, `ATA_ACPI`, and `SATA_PMP`.
- Large driver menu structure separating non-SFF, SFF custom-DMA, SFF BMDMA, and PIO-only controllers.
- Relevant target symbol: `config SATA_ACARD_AHCI`, a tristate option depending on `PCI` and selecting `SATA_HOST`.

## Control Flow
This file drives kernel configuration rather than runtime execution. Selecting `ATA` enables libata infrastructure and exposes subordinate controller options. Selecting `SATA_ACARD_AHCI` causes Kbuild to compile the ACard-specific AHCI driver and its shared `libahci` dependency via the ATA `Makefile`.

## Dependencies
- Kconfig language and the kernel config system.
- Subsystem-wide dependencies such as `HAS_IOMEM`, `BLOCK`, `PCI`, `ACPI`, `PM`, and architecture-specific symbols for many controllers.

## Integration Points
- Feeds directly into `drivers/ata/Makefile` object selection.
- Shapes whether shared libata components like `libata-sata.o`, `libahci.o`, and individual host drivers are present in the kernel.
- The ACard entry specifically ties configuration to `acard-ahci.c`.

## Risks
- Kconfig dependency mistakes can make valid drivers unavailable or selectable in unsupported environments.
- Help text is part of the maintenance surface; stale descriptions can mislead integrators even if the code still builds.
- The file is broad and central, so edits can affect many unrelated ATA drivers beyond the targeted one.

## Test/Build Signals
- The `SATA_ACARD_AHCI` entry is the build gate for the listed ACard driver.
- Top-level `ATA` selects `SCSI`, signaling the subsystem’s dependence on SCSI-layer support.
