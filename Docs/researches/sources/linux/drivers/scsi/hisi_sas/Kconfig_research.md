# Research: sources/linux/drivers/scsi/hisi_sas/Kconfig

## Purpose
This Kconfig file exposes build options for the HiSilicon SAS driver family: the shared platform driver core, optional PCI variant, and a debugfs default-enable policy.

## Important APIs/Data Structures
`CONFIG_SCSI_HISI_SAS` is a tristate option for the base HiSilicon SAS HBA support. It depends on MMIO support, ARM64 or compile-test builds, ATA support, and selects libsas, block integrity, and SATA host support. `CONFIG_SCSI_HISI_SAS_PCI` enables PCI-bus support and depends on the base driver, PCI, and ACPI. `CONFIG_SCSI_HISI_SAS_DEBUGFS_DEFAULT_ENABLE` controls the default value of the module-level debugfs enable parameter.

## Control Flow
Kernel configuration selects the base option to compile `hisi_sas_main.o` plus platform hardware versions. Selecting PCI additionally builds the v3 PCI hardware module. The debugfs option changes initial globals in `hisi_sas_main.c`.

## Dependencies
It depends on Linux SCSI, libsas, ATA/SATA, PCI, ACPI, and block integrity configuration symbols.

## Integration Points
The symbols are consumed by `hisi_sas/Makefile` and by conditional code in `hisi_sas_main.c` that sets debugfs defaults.

## Risks
The base driver selects block integrity and SATA host support, increasing build/runtime surface. PCI support requires ACPI, so non-ACPI PCI environments are intentionally excluded.

## Test/Build Signals
Build signals include successful `CONFIG_SCSI_HISI_SAS=m/y` compilation and optional `CONFIG_SCSI_HISI_SAS_PCI` compilation. Runtime signals are probe availability for platform and PCI devices according to selected options.
