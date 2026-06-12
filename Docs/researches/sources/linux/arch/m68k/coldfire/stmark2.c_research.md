# Research: sources/linux/arch/m68k/coldfire/stmark2.c

## Purpose
This file adds STMark2 board-specific device registration. It describes an SPI NOR flash attached to DSPI0, provides the DSPI controller platform device and DMA resources, configures board pin muxing, and registers SPI board info.

## Important APIs/Data Structures
- `stmark2_partitions[]`: partition table for bootloader, kernel+initramfs, and free space.
- `stmark2_spi_flash_data` and `stmark2_board_info[]`: SPI flash metadata presented as an `m25p80` device on bus 0 chip select 1.
- `dspi_spi0_info`, `dspi_spi0_resource[]`, and `dspi_spi0_device`: DSPI controller platform description, including DMA channels and IRQ.
- `stmark2_devices[]`: platform-device array currently containing only DSPI0.
- `init_stmark2()`: `device_initcall()` that configures board pads, registers devices, and registers SPI board info.

## Control Flow
During device-init time, `init_stmark2()` programs DSPI and board GPIO pin-mux registers, registers the DSPI controller platform device, and then publishes the SPI flash child description through `spi_register_board_info()`.

## Dependencies
The file depends on DSPI platform-data structures, SPI flash conventions, DMA mask support, and MCF GPIO register definitions. Actual flash access is delegated to generic SPI/MTD drivers.

## Integration Points
This board file sits above generic ColdFire device support and supplies a specific SPI topology: a DSPI controller plus a board-attached flash chip. The DSPI driver and SPI-NOR stack are the direct consumers.

## Risks
The board comments note that proper pin muxing is mandatory; if any pin assignment changes, the SPI stack fails even though the device registrations succeed. DMA resource numbers are hard-coded and board-specific.

## Test/Build Signals
- Built for `CONFIG_STMARK2`.
- Runtime validation is successful DSPI controller probe and detection of the SPI NOR partitions.
- No local tests exist.
