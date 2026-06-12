# Research: sources/linux/drivers/mtd/nand/spi/Makefile

## Purpose

This Makefile defines the object composition for the SPI-NAND framework. It aggregates the core, OTP helper, and vendor chip-description files into one `spinand.o` target.

## Important APIs/Data Structures

- `spinand-objs := core.o otp.o` establishes the common framework objects.
- Additional `spinand-objs += ...` lines add manufacturer modules such as Alliance Memory, ESMT, GigaDevice, Macronix, Micron, Toshiba, Winbond, and XTX.
- `obj-$(CONFIG_MTD_SPI_NAND) += spinand.o` connects the aggregate object to the Kconfig option.

## Control Flow

When `CONFIG_MTD_SPI_NAND` is enabled, Kbuild compiles every listed object and links them into `spinand.o`. The core file references the manufacturer descriptors as external `const struct spinand_manufacturer` objects, so all listed manufacturer objects must be present in the aggregate link.

## Dependencies

The Makefile depends on the public symbols declared in the SPI-NAND headers and on each manufacturer file providing the descriptor names consumed by `core.c`. It is indirectly gated by the Kconfig dependency on `SPI_MASTER` and selected SPI MEM/NAND core support.

## Integration Points

This is the build-time integration point between chip tables and the core detector. Adding a new manufacturer normally requires adding its `.o` file here and adding its descriptor to the manufacturer array in `core.c`.

## Risks

If a manufacturer descriptor is referenced by `core.c` but omitted here, linking fails. If an object is listed here but not referenced by the core manufacturer array, it still builds but its chips are not detectable. The monolithic target also means one broken vendor file breaks all SPI-NAND builds.

## Test/Build Signals

The main signal is a successful `CONFIG_MTD_SPI_NAND` build producing `spinand.o` with all listed objects. Link errors for missing manufacturer symbols or compile errors in any vendor table identify integration drift between this Makefile and `core.c`.
