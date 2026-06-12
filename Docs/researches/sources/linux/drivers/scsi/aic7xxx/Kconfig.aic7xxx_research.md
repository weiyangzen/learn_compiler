# Research: sources/linux/drivers/scsi/aic7xxx/Kconfig.aic7xxx

## Purpose
`Kconfig.aic7xxx` exposes build-time configuration for the Adaptec AIC7xxx Fast through Ultra160 SCSI driver, including PCI, EISA, and VLB-era AIC7770 controllers. It controls the main driver option, per-device tagged queue depth, initial reset delay, optional firmware regeneration, debugging, and diagnostic register decoding.

## Important APIs/Data Structures
- `config SCSI_AIC7XXX` is the main tristate option. It depends on `(PCI || EISA)`, `HAS_IOPORT`, and `SCSI`, and selects `SCSI_SPI_ATTRS`.
- `AIC7XXX_CMDS_PER_DEVICE` sets the maximum tagged command queue depth per device, defaulting to 32.
- `AIC7XXX_RESET_DELAY_MS` sets the initial bus reset delay, defaulting to 5000 ms.
- `AIC7XXX_BUILD_FIRMWARE` controls in-build firmware/header regeneration.
- `AIC7XXX_DEBUG_ENABLE`, `AIC7XXX_DEBUG_MASK`, and `AIC7XXX_REG_PRETTY_PRINT` control compiled debug support and register decoding tables.

## Control Flow
This Kconfig file determines which build paths are active. Enabling `SCSI_AIC7XXX` builds `aic7xxx.o`. PCI and EISA sub-options influence object inclusion in the Makefile, notably `aic7xxx_pci.o`, `aic7xxx_osm_pci.o`, `aic7770.o`, and `aic7770_osm.o`.

## Dependencies
- Depends on Kconfig symbols `PCI`, `EISA`, `HAS_IOPORT`, `SCSI`, and `PREVENT_FIRMWARE_BUILD`.
- Selects `SCSI_SPI_ATTRS`.
- Help text references `Documentation/scsi/aic7xxx.rst` and debug definitions in `drivers/scsi/aic7xxx/aic7xxx.h`.

## Integration Points
- Consumed by `drivers/scsi/aic7xxx/Makefile` through `CONFIG_SCSI_AIC7XXX`, `CONFIG_EISA`, `CONFIG_PCI`, `CONFIG_AIC7XXX_BUILD_FIRMWARE`, and `CONFIG_AIC7XXX_REG_PRETTY_PRINT`.
- The EISA capability enables the AIC7770 platform glue represented by `aic7770.c` and `aic7770_osm.c`.
- Queue depth and reset-delay values are part of the driver’s runtime policy as consumed by AIC7xxx core/OSM sources.

## Risks
- High tag depth can increase memory allocation failures on systems with many devices.
- Firmware regeneration adds build-time toolchain dependencies and should be reserved for firmware source work.
- Debug code defaults to compiled in, which may have size or performance impact even when the mask is zero.
- Because the main dependency is `(PCI || EISA)`, test matrices need both bus families to cover conditional object inclusion.

## Test/Build Signals
- `SCSI_AIC7XXX=m/y` should build the aggregate `aic7xxx` object.
- With `CONFIG_EISA=y`, `aic7770.o` and `aic7770_osm.o` should be included.
- With `CONFIG_PCI=y`, PCI-specific AIC7xxx objects should be included.
- Pretty-print and firmware-build options should respectively include/generate register print and sequence/register header artifacts.
