# Research: sources/linux/include/linux/spi/flash.h

## Purpose
This header defines board-specific platform data for SPI flash devices, especially legacy DataFlash or m25p-style devices that need static description.

## Important APIs/data structures
`struct flash_platform_data` contains an optional device name, static MTD partition array, partition count, and optional flash type string for chips that cannot be queried reliably.

## Control flow
Board initialization passes this data when creating an SPI flash device. The flash driver uses it to name the device, apply static partitions, and select a chip type if runtime identification is unavailable.

## Dependencies
It forward-declares `struct mtd_partition` and otherwise uses basic C types.

## Integration points
The header connects SPI flash drivers with MTD partitioning and legacy board files.

## Risks
Static partition tables must match actual flash geometry and sector alignment, especially for DataFlash with non-power-of-two sizes. Incorrect `type` can select incompatible command handling.

## Test/build signals
Build signals include flash platform data compilation. Runtime signals include expected MTD device names, partitions, and chip identification behavior.
