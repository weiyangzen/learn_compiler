# Research: sources/linux/drivers/mtd/spi-nor/Makefile

## Purpose
`spi-nor/Makefile` composes the SPI NOR core object from common framework files and manufacturer-specific tables, then includes controller drivers when SPI NOR support is enabled.

## Important APIs/Data Structures
- `spi-nor-objs` lists core framework objects: `core.o`, `sfdp.o`, `swp.o`, `otp.o`, and `sysfs.o`.
- Manufacturer objects include `atmel.o`, `eon.o`, `esmt.o`, `everspin.o`, `gigadevice.o`, `intel.o`, `issi.o`, `macronix.o`, `micron-st.o`, `spansion.o`, `sst.o`, `winbond.o`, and `xmc.o`.
- `spi-nor-$(CONFIG_DEBUG_FS) += debugfs.o` conditionally adds debugfs support.
- `obj-$(CONFIG_MTD_SPI_NOR)` selects `spi-nor.o` and `controllers/`.

## Control Flow
There is no runtime control flow. Kbuild links the listed objects into the composite `spi-nor.o` when `CONFIG_MTD_SPI_NOR` is enabled and descends into the controllers directory under the same condition.

## Dependencies
The file depends on Kbuild composite object conventions and Kconfig symbol `CONFIG_MTD_SPI_NOR`; debugfs support depends on `CONFIG_DEBUG_FS`.

## Integration Points
It is the build-time bridge between SPI NOR core code, manufacturer flash tables such as `atmel.c`, and hardware controller drivers selected below `controllers/`.

## Risks
Adding a new manufacturer table without listing it here prevents the table from linking into the core. The controllers directory is only visited when the framework is enabled, so controller Kconfig symbols cannot produce objects alone.

## Test/Build Signals
Build tests should verify `spi-nor.o` contents with `CONFIG_MTD_SPI_NOR=y/m`, `debugfs.o` inclusion under `CONFIG_DEBUG_FS`, and controller objects selected by their own Makefile.
