# Research: sources/linux/drivers/input/misc/adxl34x-spi.c

## Purpose
This file is the SPI transport wrapper for the ADXL345/ADXL346 accelerometer core. It encodes the ADXL34x SPI command bits, provides bus operations for single-register and multi-byte reads, enforces the maximum supported SPI clock, and delegates all sensor/input behavior to `adxl34x.c`.

## Important APIs and Data Structures
`adxl34x_spi_bops` is the `struct adxl34x_bus_ops` instance with `BUS_SPI`, `adxl34x_spi_read()`, `adxl34x_spi_write()`, and `adxl34x_spi_read_block()`. Command helpers form write, read, and multibyte-read opcodes with the ADXL34x SPI read and multibyte bits.

`MAX_SPI_FREQ_HZ` limits operation to 5 MHz. `MAX_FREQ_NO_FIFODELAY` marks the frequency above which the core should add a FIFO-pop delay between repeated sample reads.

## Control Flow
`adxl34x_spi_probe()` rejects devices whose `max_speed_hz` exceeds the datasheet maximum. It then calls `adxl34x_probe()` with the SPI IRQ, a `fifo_delay_default` flag derived from the SPI clock, and the SPI bus operations. The returned core pointer is stored with `spi_set_drvdata()`.

The SPI driver uses `adxl34x_groups` for sysfs and `adxl34x_pm` for sleep PM.

## Dependencies
This wrapper depends on Linux SPI, PM, input bus constants, and local `adxl34x.h`. It relies on `spi_w8r8()`, `spi_write()`, and `spi_write_then_read()` for transport.

## Integration Points
It is matched as a SPI driver named `adxl34x`. Board or firmware description must provide a valid IRQ and a max clock at or below 5 MHz. The core creates the input device and handles device detection, register initialization, and interrupts.

## Risks
The driver has no OF/SPI ID table in this file beyond the driver name, so platform binding must match that name. Clock-rate validation is strict. FIFO delay behavior is inferred solely from `max_speed_hz`; if the effective controller timing differs, repeated FIFO reads may need attention.

## Test and Build Signals
Build success requires the shared ADXL34x core exports. Runtime smoke tests should verify probe rejection above 5 MHz, successful probe at supported clocks, valid DEVID detection in the core, interrupt-driven sample reporting, and no FIFO corruption when using clocks above 1.5 MHz.
