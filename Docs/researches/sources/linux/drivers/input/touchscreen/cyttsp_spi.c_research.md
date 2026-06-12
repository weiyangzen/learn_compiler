# Research: sources/linux/drivers/input/touchscreen/cyttsp_spi.c

## Purpose

This file is the SPI transport wrapper for the Cypress TTSP Gen3 core. It configures SPI mode, implements full-duplex TTSP command framing with ACK validation, and delegates shared touchscreen behavior to `cyttsp_probe()`.

## Important APIs/Data Structures

- `cyttsp_spi_xfer()` builds TTSP SPI command frames, performs `spi_sync()`, and checks the protocol ACK bytes.
- `cyttsp_spi_read_block_data()` and `cyttsp_spi_write_block_data()` adapt the core bus callbacks to read/write opcodes.
- `cyttsp_spi_bus_ops` advertises `BUS_SPI`.
- `cyttsp_spi_probe()` sets 8-bit SPI mode 0 and calls `cyttsp_probe()` with enough buffer space for write and read frames.

## Control Flow

Probe configures the SPI device, runs `spi_setup()`, calls the shared core probe with a transfer buffer sized as two `CY_SPI_DATA_BUF_SIZE` regions, and stores the returned pointer. For each core transaction, `cyttsp_spi_xfer()` clears the write and read buffers, writes a fixed two-byte header, register index, and operation code. Write operations append payload to one transfer; read operations send the command transfer then receive the data in a second transfer. After `spi_sync()`, the wrapper validates `0x62 0x9d` at the synchronization bytes before reporting success.

## Dependencies

- `cyttsp_core.h` for core contracts and PM ops.
- SPI core APIs and `SPI_MODE_0`.
- OF compatibles `cypress,cy8ctma340` and `cypress,cy8ctst341`.

## Integration Points

- The core owns reset, input, and PM; this file only transports register blocks.
- The SPI protocol requires full-duplex transfers even for writes.
- `MODULE_ALIAS("spi:cyttsp")` supports legacy SPI modalias binding.

## Risks

- Only an 8-bit register value is placed into the command frame even though the bus API receives a 16-bit address.
- The function may continue after a negative `spi_sync()` to perform ACK checking, returning `-EIO` for bad ACK rather than the original transport error.
- The ACK validation assumes protocol version 2 synchronization bytes.
- Maximum transfer length is capped at 128 bytes.

## Test/Build Signals

- Build signal: the SPI module links against exported core symbols.
- Probe signal: `spi_setup()` must succeed before the core can initialize the chip.
- Runtime signal: failed ACK debug output indicates framing or device-state problems.
