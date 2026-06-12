# Research: sources/linux/drivers/staging/iio/addac/adt7316-spi.c

## Purpose
This file is the SPI transport wrapper for the ADT7316/ADT7516 family. It provides SPI register access callbacks and delegates common IIO functionality to `adt7316.c`.

## Important APIs/Data Structures
It defines SPI command bytes `ADT7316_SPI_CMD_READ` and `ADT7316_SPI_CMD_WRITE`, a maximum SPI clock of 5 MHz, and bus callbacks for single/multi-byte read/write. The SPI probe constructs `struct adt7316_bus` and calls the shared `adt7316_probe()`.

## Control Flow
Probe rejects devices above 5 MHz, sends three writes to register 0 to switch the chip from default I2C protocol to SPI protocol, then invokes the shared probe with `spi_dev->modalias`. Multi-read writes a register-select command, then reads bytes with `spi_write_then_read()`. Multi-write constructs a command/register/data buffer and sends it with `spi_write()`.

## Dependencies
The wrapper depends on SPI core, the shared ADT7316 header/core, module SPI registration, and shared PM ops.

## Integration Points
It registers SPI IDs and OF compatibles for all supported ADT7316/ADT7516 variants. It integrates with the shared core through the `adt7316_bus` callbacks and `adt7316_pm_ops`.

## Risks
The protocol-switch writes ignore return values, so a failed switch may only appear later. Multi-write uses a fixed stack buffer sized by register max plus two command bytes, so count clamping is important. Chip identity depends on `modalias` matching the shared core's name parser.

## Test/Build Signals
Build signals include `adt7316-spi.o` compiling and linking against `adt7316_probe()`. Runtime signals include SPI speed validation, successful shared IIO registration, and visible attributes for the correct chip family.
