# Research: sources/linux/drivers/iio/pressure/mprls0025pa_spi.c

## Purpose
This file implements the SPI transport for Honeywell MicroPressure MPR sensors and hands common pressure/IIO logic to `mpr_common_probe()`.

## Important APIs/Data Structures
`mpr_spi_xfer()` is used for both `read` and `write` in `mpr_spi_ops`. It prepares a two-transfer SPI transaction: a dummy delay-only transfer to satisfy chip-select setup timing, followed by a full-duplex command/response transfer of the requested packet length.

## Control Flow
Probe calls `mpr_common_probe(&spi->dev, &mpr_spi_ops, spi->irq)`. The common core invokes the same SPI transfer helper to send `MPR_CMD_SYNC` and later issue `MPR_CMD_NOP` while receiving status plus pressure bytes.

## Dependencies
The wrapper depends on SPI core APIs, delay-unit support in `struct spi_transfer`, module tables, and `mprls0025pa.h`.

## Integration Points
It matches OF compatible `honeywell,mprls0025pa` and SPI id `mprls0025pa`, and imports `IIO_HONEYWELL_MPRLS0025PA`. The SPI IRQ is forwarded to the shared core for EOC completion support.

## Risks
SPI mode and speed are not enforced in this wrapper. The transport uses full-duplex buffers even for writes, so packet length validation and shared buffer contents must remain consistent with the core's command sequence.

## Test/Build Signals
Build with SPI and the MPR common core. Runtime coverage should verify command delay timing, IRQ and polling modes, transfer length bounds, and raw pressure samples through both direct and triggered-buffer paths.

