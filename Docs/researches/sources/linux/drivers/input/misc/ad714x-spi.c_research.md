# Research: sources/linux/drivers/input/misc/ad714x-spi.c

## Purpose

This file implements the SPI transport glue for the Analog Devices AD714x capacitive touch sensor core. It formats AD714x SPI commands, performs big-endian word transfers, and delegates device setup to the shared core.

## Important APIs/Data Structures

- `AD714x_SPI_CMD_PREFIX` and `AD714x_SPI_READ` encode the command word format.
- `ad714x_spi_read()` builds a two-transfer SPI message: command transmit followed by data receive.
- `ad714x_spi_write()` writes command and data words in one SPI transaction.
- `ad714x_spi_probe()` sets `bits_per_word`, runs `spi_setup()`, and calls `ad714x_probe()` with bus type `BUS_SPI`.

## Control Flow

Probe configures the SPI device for 8-bit words, applies SPI setup, invokes the shared AD714x core with SPI callbacks and IRQ, and stores the returned chip pointer as driver data. Reads prepare a big-endian command word with read bit set, receive `len` big-endian data words into the shared transfer buffer, convert them, and return. Writes send a big-endian command word without the read bit plus a big-endian data word.

## Dependencies

The file depends on SPI core APIs, input bus constants, PM hooks from `ad714x.h`, and the shared AD714x core.

## Integration Points

It registers an SPI driver named `ad714x_captouch`; platform or firmware SPI device creation supplies the IRQ and compatible/modalias information. It shares PM handling with the AD714x core.

## Risks

There is no explicit SPI device ID or OF table in this file, so matching depends on external modalias setup. Transfer buffer sizing must be sufficient for command plus requested data words. SPI command bit formatting is transport-critical.

## Test/Build Signals

Signals include successful `spi_setup()`, `ad714x_probe()` success, SPI read/write traffic with command prefix `0xe000`, driver data set, and clean linkage with the shared AD714x core.
