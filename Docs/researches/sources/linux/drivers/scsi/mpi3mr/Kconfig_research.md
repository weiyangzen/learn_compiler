# Research: sources/linux/drivers/scsi/mpi3mr/Kconfig

## Purpose
This Kconfig fragment exposes the Broadcom MPI3 storage controller driver to the Linux SCSI configuration system. It defines the `SCSI_MPI3MR` symbol that controls whether the driver is built in, built as a module, or omitted.

## Important APIs/data structures
The only configuration symbol is `config SCSI_MPI3MR`, a tristate entry named `"Broadcom MPI3 Storage Controller Device Driver"`. It depends on `PCI` and `SCSI`, selects `BLK_DEV_BSGLIB` for block scatter-gather library support, and selects `SCSI_SAS_ATTRS` for SAS transport attributes. The help text identifies it as the driver for MPI3 based Storage and RAID controllers.

## Control flow
There is no runtime control flow. At configuration time, the symbol is visible only when PCI and SCSI support are enabled. When the symbol is enabled, Kbuild uses the matching Makefile entry to compile the `mpi3mr` driver object as built-in or modular code according to the tristate value.

## Dependencies
The declared hard dependencies are Linux PCI and SCSI core support. The selected dependencies indicate that the driver expects block scatter-gather helper infrastructure and SCSI SAS attribute support to be available whenever `SCSI_MPI3MR` is enabled.

## Integration points
This file integrates with the parent SCSI Kconfig tree by contributing the `SCSI_MPI3MR` symbol. The symbol is consumed by `sources/linux/drivers/scsi/mpi3mr/Makefile` through `obj-$(CONFIG_SCSI_MPI3MR) += mpi3mr.o`, which links the driver's OS, firmware, application, and transport objects.

## Risks
Because `BLK_DEV_BSGLIB` and `SCSI_SAS_ATTRS` are selected rather than depended on, enabling this driver can force those support components into the build. Any missing parent Kconfig inclusion would make the symbol unavailable even though the Makefile references it. The concise help text does not enumerate exact PCI IDs or controller families, so user-facing configuration depends on the broader SCSI menu context.

## Test/build signals
Configuration tests should verify that `SCSI_MPI3MR=y` builds the driver into the kernel and `SCSI_MPI3MR=m` builds `mpi3mr.ko`. A useful Kconfig signal is that the entry is hidden when either `PCI` or `SCSI` is disabled and that enabling it also enables the selected block scatter-gather and SAS attribute symbols.
