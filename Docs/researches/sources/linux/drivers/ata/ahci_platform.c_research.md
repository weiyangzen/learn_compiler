# Research: sources/linux/drivers/ata/ahci_platform.c

## Purpose
`ahci_platform.c` is the generic platform-bus counterpart to the PCI driver in `ahci.c`. It provides a minimal probe wrapper for AHCI controllers that fit the common `ahci_platform` resource model without needing additional SoC glue, and it acts as the generic fallback that some other wrappers eventually instantiate or reuse.

## Important APIs/Data Structures
- `ahci_port_info` and `ahci_port_info_nolpm`: default platform `ata_port_info` templates, with the ACPI `APMC0D33` path forcing `ATA_FLAG_NO_LPM`.
- `ahci_probe()`: generic platform probe.
- `ahci_platform_sht`: `scsi_host_template` built from `AHCI_SHT(DRV_NAME)`.
- Match tables: OF compatibles for `generic-ahci`, `ibm,476gtr-ahci`, `hisilicon,hisi-ahci`, `cavium,octeon-7130-ahci`; ACPI match table for the no-LPM case.

## Control Flow
Probe gets generic platform resources with reset support enabled, enables those resources, applies a small Hisilicon quirk (`AHCI_HFLAG_NO_FBS | AHCI_HFLAG_NO_NCQ`) when the device is compatible with `hisilicon,hisi-ahci`, picks match-data-specific `ata_port_info` when provided, and activates the host through `ahci_platform_init_host()`. On failure it disables resources and returns the error.

Suspend, resume, remove, and shutdown are all delegated to generic platform helpers. This file intentionally stays minimal so SoC-specific drivers can either reuse it conceptually or replace only the parts they need.

## Dependencies
- `linux/ahci_platform.h` resource helpers.
- Generic AHCI/shared definitions from `ahci.h`.
- libata host activation through `ahci_platform_init_host()`.

## Integration Points
- Serves as the baseline that many other platform drivers in this subset extend or emulate.
- Is directly populated by wrappers like `ahci_octeon.c`.
- Device match data can override the default `ata_port_info`, as seen in the ACPI no-LPM entry.

## Risks
- The minimal design means any missing SoC quirk must be handled elsewhere; misusing this driver for hardware that needs special PHY or reset handling will fail late.
- The Hisilicon special case is embedded directly in probe and is easy to overlook when adding similar variants.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_driver)` plus OF and ACPI device tables.
- PM is explicit through `SIMPLE_DEV_PM_OPS(ahci_pm_ops, ahci_platform_suspend, ahci_platform_resume)`.
- Runtime validation is simple: successful generic resource discovery and host activation without additional vendor hooks.
