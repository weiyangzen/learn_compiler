# Research: sources/linux/include/linux/spi/spi-fsl-dspi.h

## Purpose
This header defines platform data for the Freescale DSPI controller driver.

## Important APIs/data structures
`struct fsl_dspi_platform_data` contains chip-select count, bus number, SCK-to-CS delay, and CS-to-SCK delay.

## Control flow
Board/platform code supplies these values before controller registration. The DSPI driver uses them to size chip-select handling, assign the bus number, and program timing delays.

## Dependencies
It relies on kernel integer types supplied by consuming contexts.

## Integration points
The platform data connects Freescale DSPI board descriptions with the SPI core controller registration.

## Risks
Incorrect timing delays can violate attached device requirements. Wrong chip-select count or bus number can prevent device matching or select the wrong target.

## Test/build signals
Build signals include DSPI platform code compiling. Runtime signals include registered controller bus number, correct chip-select count, and device-compatible timing.
