# Research: sources/linux/drivers/scsi/arm/Kconfig

## Purpose
This Kconfig file defines SCSI controller configuration options for Acorn ARM systems. It lets users select supported and partially supported Acorn-era SCSI host adapters and related transfer features.

## Important APIs/Data Structures
- `CONFIG_SCSI_ACORNSCSI_3` enables the Acorn aka30 SCSI card driver and selects `SCSI_SPI_ATTRS`.
- `CONFIG_SCSI_ACORNSCSI_SYNC` enables SCSI-2 synchronous transfer negotiation for the Acorn SCSI card.
- `CONFIG_SCSI_ARXESCSI`, `CONFIG_SCSI_CUMANA_2`, `CONFIG_SCSI_EESOXSCSI`, and `CONFIG_SCSI_POWERTECSCSI` enable supported Acorn SCSI adapters.
- `CONFIG_SCSI_CUMANA_1` and `CONFIG_SCSI_OAK1` are under a "not fully supported" comment and select `SCSI_SPI_ATTRS`.
- All driver options depend on `ARCH_ACORN && SCSI`, except the sync option, which depends on `SCSI_ACORNSCSI_3`.

## Control Flow
There is no runtime control flow. The file controls build-time symbol availability and dependency resolution. When a symbol is selected as built-in or module, the sibling Makefile maps it to driver objects. The sync option gates behavior inside the Acorn SCSI driver rather than building a separate object in this file.

## Dependencies
The primary dependencies are the Acorn ARM architecture and the generic SCSI subsystem. Some legacy SPI-style drivers select `SCSI_SPI_ATTRS` to provide SCSI parallel interface attributes. `SCSI_ACORNSCSI_SYNC` depends on the Acorn SCSI driver symbol and is intentionally disabled unless that driver is configured.

## Integration Points
- The sibling Makefile consumes these symbols to build `acornscsi_mod.o`, `arxescsi.o`, `cumana_1.o`, `cumana_2.o`, `eesox.o`, `oak.o`, `powertec.o`, and shared support objects.
- Help text communicates hardware support boundaries and risk; the Cumana I and Oak options are explicitly grouped as not fully supported.
- `SCSI_ACORNSCSI_SYNC` integrates with the Acorn driver source as a feature toggle for synchronous negotiation.

## Risks
- The options are architecture-specific; enabling them outside `ARCH_ACORN` would produce irrelevant or broken builds.
- The sync-transfer option is documented as potentially unsafe for devices that implement negotiation incorrectly.
- "Not fully supported" drivers may compile but require extra runtime caution and hardware-specific validation.
- Build dependencies for shared support objects are indirect through the Makefile; Kconfig changes must remain aligned with object selection.

## Test/Build Signals
- Build matrix should include `ARCH_ACORN` with each tristate set to built-in and module where supported.
- Confirm `SCSI_SPI_ATTRS` is selected when AcornSCSI 3, Cumana I, or Oak is enabled.
- Verify non-Acorn configurations do not expose these options.
- For `SCSI_ACORNSCSI_SYNC`, test both enabled and disabled builds of the Acorn SCSI driver.
