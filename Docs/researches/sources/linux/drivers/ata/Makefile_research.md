# Research: sources/linux/drivers/ata/Makefile

## Purpose
This Makefile assembles libata and all ATA host drivers. It maps Kconfig symbols to object files and composes shared libata feature objects.

## Important APIs/Data Structures
- Top-level rule: `obj-$(CONFIG_ATA) += libata.o`.
- ACard-specific rule: `obj-$(CONFIG_SATA_ACARD_AHCI) += acard-ahci.o libahci.o`.
- Shared libata composition: `libata-y := libata-core.o libata-scsi.o libata-eh.o libata-transport.o libata-trace.o` with conditional additions like `libata-sata.o`, `libata-sff.o`, `libata-pmp.o`, and `libata-acpi.o`.
- Driver grouping comments partition non-SFF, SFF custom-DMA, BMDMA, and PIO-only implementations.

## Control Flow
This is build-time dispatch only. Kbuild evaluates config symbols and pulls in the matching host drivers plus common libata pieces. For the listed ACard driver, enabling `CONFIG_SATA_ACARD_AHCI` adds `acard-ahci.o` and `libahci.o` to the build, while the shared `libata.o` aggregate is controlled by `CONFIG_ATA`.

## Dependencies
- Kbuild make fragment syntax.
- Config symbols defined in `drivers/ata/Kconfig`.
- Source files and shared objects across the ATA subsystem.

## Integration Points
- Connects `SATA_ACARD_AHCI` from Kconfig to `acard-ahci.c`.
- Ensures the ACard variant links against `libahci.o`, reflecting its implementation as an AHCI specialization rather than a standalone stack.
- Shared `libata` composition signals the common runtime services available to all selected host drivers.

## Risks
- Ordering comments near the end (`PATA_ACPI`, `ATA_GENERIC`, `PATA_LEGACY`) show that object order matters for some drivers; careless edits can change probe behavior.
- Because multiple drivers share helper objects like `libahci.o`, subsystem-wide interface changes can break several targets at once.

## Test/Build Signals
- This file is the authoritative build signal for whether the ACard driver and its dependencies are linked.
- Conditional `libata-*` composition also indicates which subsystem capabilities are present in a given configuration.
