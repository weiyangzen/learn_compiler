# Research: sources/linux/drivers/mtd/spi-nor/Kconfig

## Purpose
`spi-nor/Kconfig` defines user-visible configuration for the SPI NOR framework, sector erase policy, software write-protection boot behavior, and inclusion of controller drivers.

## Important APIs/Data Structures
- `menuconfig MTD_SPI_NOR` enables the SPI NOR framework and depends on `MTD` and `SPI_MASTER`.
- `MTD_SPI_NOR_USE_4K_SECTORS` selects whether supported flashes prefer 4 KiB erase sectors.
- The software write-protection choice includes `MTD_SPI_NOR_SWP_DISABLE`, `MTD_SPI_NOR_SWP_DISABLE_ON_VOLATILE`, and `MTD_SPI_NOR_SWP_KEEP`.
- The file sources `drivers/mtd/spi-nor/controllers/Kconfig`.

## Control Flow
There is no runtime control flow. At configuration time, enabling `MTD_SPI_NOR` selects `SPI_MEM`, exposes the sector and write-protection options, and then exposes controller-specific choices.

## Dependencies
The framework depends on MTD and SPI master support. Controller symbols in the sourced Kconfig add platform and I/O memory dependencies.

## Integration Points
These symbols drive compilation in `spi-nor/Makefile` and controller Makefiles. The software write-protection options influence SPI NOR core behavior at boot, while the 4 KiB-sector option affects erase-size selection and can affect parsers such as the Qualcomm SMEM parser.

## Risks
The file repeats `depends on MTD` on `MTD_SPI_NOR`, which is harmless but redundant. The 4 KiB erase default improves small-update behavior but can be incompatible with filesystems or platform partition assumptions. Write-protection defaults affect whether flash is unlocked automatically at boot.

## Test/Build Signals
Configuration tests should cover `MTD_SPI_NOR=m/y/n`, each SWP choice, disabled 4 KiB sectors, and controller symbol visibility. Build signals include `spi-nor.o` and the controllers subdirectory being selected only when `CONFIG_MTD_SPI_NOR` is enabled.
