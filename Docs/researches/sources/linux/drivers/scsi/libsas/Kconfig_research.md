# Research: sources/linux/drivers/scsi/libsas/Kconfig

## Purpose

`Kconfig` declares the configuration switches for the SAS libsas helper library, optional libata integration, and optional host-side SMP request interpretation. It determines which libsas features are visible to kernel configuration and which dependency constraints must be satisfied before those features can be built.

## Important APIs/Data Structures

- `config SCSI_SAS_LIBSAS`: tristate option for the core SAS domain transport helper library. It depends on `SCSI` and selects `SCSI_SAS_ATTRS`.
- `config SCSI_SAS_ATA`: bool option enabling ATA support inside libsas. It depends on `SCSI_SAS_LIBSAS` and requires `ATA = y` or `ATA = SCSI_SAS_LIBSAS`, then selects `SATA_HOST`.
- `config SCSI_SAS_HOST_SMP`: bool option enabling an SMP interpreter for SAS hosts. It defaults to `y` when `SCSI_SAS_LIBSAS` is enabled.

## Control Flow

This file is declarative rather than executable. During kernel configuration, enabling `SCSI_SAS_LIBSAS` makes the core helper library eligible for build. Selecting ATA support adds SATA/libata support to the libsas object composition. Selecting host SMP support adds host SMP interpretation code. The dependency expressions prevent invalid combinations where libsas would refer to SCSI, ATA, or transport attributes that are unavailable.

## Dependencies

The core option depends on the SCSI subsystem and selects SAS transport attributes. ATA support depends on both libsas and compatible libata availability. Host SMP support depends on libsas. These symbols are consumed by the local `Makefile` to decide whether `sas_ata.o` and `sas_host_smp.o` are included.

## Integration Points

- Kernel configuration UI and generated `.config`.
- `drivers/scsi/libsas/Makefile`, which maps `CONFIG_SCSI_SAS_LIBSAS`, `CONFIG_SCSI_SAS_ATA`, and `CONFIG_SCSI_SAS_HOST_SMP` to object inclusion.
- SAS low-level drivers that use the libsas domain-device model.
- libata/SATA host support when `SCSI_SAS_ATA` is selected.

## Risks

- The ATA dependency must keep built-in/module combinations valid; otherwise libsas could be built without required libata/SATA symbols.
- `SCSI_SAS_HOST_SMP` defaults to enabled, so host SMP code is included unless a size-sensitive configuration disables it.
- Since `SCSI_SAS_ATA` is a bool tied to a tristate core, module-vs-built-in dependency changes in surrounding Kconfig symbols could break link ordering if not preserved.

## Test/Build Signals

- Configuration tests should cover `SCSI_SAS_LIBSAS=n`, built-in, and module cases.
- ATA-enabled builds should compile `sas_ata.o` and link against libata/SATA host symbols.
- Host SMP-enabled builds should compile `sas_host_smp.o`; disabling the option should omit it while preserving the core libsas build.
