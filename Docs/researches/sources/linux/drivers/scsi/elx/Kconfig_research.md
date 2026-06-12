# Research: sources/linux/drivers/scsi/elx/Kconfig

## Purpose
This Kconfig file defines the `SCSI_EFCT` option for the Emulex Fibre Channel Target driver. It gates compilation of the EFCT SLI-4 target-mode stack under the SCSI driver configuration.

## Important APIs/Data Structures
- `config SCSI_EFCT` is a tristate option titled "Emulex Fibre Channel Target".
- Dependencies require `PCI`, `SCSI`, `TARGET_CORE`, and `SCSI_FC_ATTRS`.
- The option selects `CRC_T10DIF`, indicating DIF/T10 protection support is required by the driver.

## Control Flow
There is no runtime flow. At configuration time, the symbol becomes available only when all dependencies are met. The sibling Makefile uses `CONFIG_SCSI_EFCT` to build the composite `efct.o` object from EFCT, libefc, and SLI sources.

## Dependencies
The driver is only buildable with PCI support, the SCSI core, Linux target core, Fibre Channel transport attributes, and CRC T10 DIF support. These constraints reflect EFCT's role as a PCI Fibre Channel target-mode driver.

## Integration Points
- Consumed by `sources/linux/drivers/scsi/elx/Makefile`.
- Enables the `efct_driver.c` PCI module and related transport, hardware, target, and protocol files.
- Integrates with Linux target core and Fibre Channel class/transport infrastructure.

## Risks
- Missing dependencies make the option invisible, which can confuse builds expecting EFCT artifacts.
- Selecting CRC support increases dependency surface and must stay aligned with DIF use in the EFCT code.
- The Kconfig only describes the top-level option; subcomponent build consistency is enforced by the Makefile.

## Test/Build Signals
- With all dependencies enabled, menuconfig should expose `SCSI_EFCT`.
- `CONFIG_SCSI_EFCT=y` should link EFCT into the kernel; `m` should build an `efct` module.
- Build failures in dependent EFCT subobjects indicate Makefile/source integration issues rather than this Kconfig alone.
