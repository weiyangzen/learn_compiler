# Research: sources/linux/drivers/spi/spi-butterfly.c

## Purpose
This file implements a parallel-port adapter driver that bitbangs SPI to an AVR Butterfly board and its AT45 dataflash. It bridges a parport device to the generic SPI bitbang framework, powers/resets the board through parallel-port pins, and registers a dataflash SPI child device.

## Important APIs/Data Structures
`struct butterfly` embeds `struct spi_bitbang` and stores the parport, parport device, last output data byte, optional SPI children, and board-info records. The file defines parport pin masks for reset, SCK, MOSI, MISO, VCC, and CS. It supplies `setsck`, `setmosi`, `getmiso`, `butterfly_chipselect`, and `butterfly_txrx_word_mode0`, then uses `spi-bitbang-txrx.h` for the actual mode-0 word loop. The module registers a `struct parport_driver`.

## Control Flow
When a parport is matched, `butterfly_attach` rejects multiple instances, allocates a SPI host, sets bus number and chip-select count, wires the bitbang callbacks, registers and claims the parport device, powers the board, holds and releases reset, starts the bitbang SPI controller, and creates a `mtd_dataflash` SPI device on chip select 1 with static partition data. `butterfly_detach` stops the bitbang controller, powers off the adapter, releases/unregisters the parport device, and drops the SPI controller reference.

## Dependencies
The file depends on Linux parport, SPI core, SPI bitbang utilities, SPI flash platform data, MTD partitions, delay, module, and scheduler/device headers. It includes `spi-bitbang-txrx.h`, which requires the local pin manipulation helpers to be defined first.

## Integration Points
The parport subsystem discovers physical parallel ports and invokes attach/detach. The SPI core sees a bitbang host on bus 42 with two chip selects. The MTD dataflash driver binds to the created `mtd_dataflash` child and receives static partition information named `bookkeeping` and `filesystem`.

## Risks
The driver has a single global `butterfly` pointer, so only one adapter can exist. It assumes the hardware is attached and does no robust device detection. Parallel-port control bits may be inverted, so pin mapping errors can hold reset, power, or CS incorrectly. Only SPI mode 0 is implemented. Static bus number 42 and fixed partitioning can conflict with unusual systems or flash variants.

## Test/Build Signals
Build signals include successful linkage with parport, SPI bitbang, and MTD partition APIs. Runtime signals include parport attach messages, successful `spi_bitbang_start`, creation of the dataflash SPI device, readable MTD partitions, correct mode-0 waveforms on the parport pins, and clean detach with VCC off and resources released.
