# Research: sources/linux/drivers/iio/pressure/abp2030pa_spi.c

## Purpose
This file implements the SPI transport wrapper for the Honeywell ABP2 common pressure sensor core. It maps common read/write requests onto a single full-duplex SPI transfer.

## Important APIs/Data Structures
- `abp2_spi_xfer()` fills `data->tx_buf[0]`, sets TX/RX buffers, validates transfer size, and calls `spi_sync_transfer()`.
- `abp2_spi_ops` uses the same transfer callback for both reads and writes.
- OF and SPI ID tables match `honeywell,abp2030pa` / `abp2030pa`.

## Control Flow
The SPI probe immediately delegates to `abp2_common_probe(&spi->dev, &abp2_spi_ops, spi->irq)`. Measurement flow is driven by the common core; each command or NOP read becomes a synchronous SPI transfer of the requested byte count.

## Dependencies
- SPI core, module device tables, and ABP2 common core/header.
- Namespace import `IIO_HONEYWELL_ABP2030PA`.
- Optional SPI IRQ is passed through as the end-of-conversion signal.

## Integration Points
- Built by `CONFIG_ABP2030PA_SPI`, which selects `CONFIG_ABP2030PA`.
- Shares the same compatible as the I2C wrapper but is instantiated from an SPI bus.
- Common core owns all IIO registration and buffered/direct data handling.

## Risks
- Full-duplex transfer means response contents during command writes are ignored; protocol changes requiring separate phases would need core/wrapper changes.
- Packet-size guard prevents overflow but cannot validate SPI mode, chip-select timing, or bus electrical issues.
- Same module/device name as I2C at the driver level can make logs ambiguous without bus context.

## Test/Build Signals
- Build requires `CONFIG_ABP2030PA_SPI` and `SPI_MASTER`.
- Runtime validation should check SPI mode from board data, exact 3-byte and 7-byte transfers, direct raw reads, and triggered buffer operation.
