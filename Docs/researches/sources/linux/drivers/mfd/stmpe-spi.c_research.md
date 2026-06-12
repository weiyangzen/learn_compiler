# Research: sources/linux/drivers/mfd/stmpe-spi.c

## Purpose

This file is the SPI transport driver for STMPE MFD devices. It implements STMPE register access over SPI, performs SPI-specific initialization, enforces the device speed limit, and delegates common setup to the STMPE core.

## Important APIs/Data Structures

- `READ_CMD` marks SPI register reads.
- `spi_reg_read()` uses `spi_w8r16()` and returns the high byte of the response.
- `spi_reg_write()` sends a two-byte command containing value and register.
- `spi_block_read()` and `spi_block_write()` loop over single-register operations.
- `spi_init()` sets `bits_per_word`, optionally writes STMPE811 SPI configuration, and calls `spi_setup()`.
- `spi_ci` is the `struct stmpe_client_info` passed to `stmpe_probe()`.

## Control Flow

Probe rejects SPI clocks above 1 MHz, fills the client-info structure with IRQ, device, and client pointers, and calls `stmpe_probe()` with the SPI ID's part number. During common probe, `spi_init()` may be invoked to configure bits-per-word and STMPE811 SPI mode. Remove retrieves the common `struct stmpe` and calls `stmpe_remove()`.

## Dependencies

The file depends on SPI core helpers, STMPE core PM ops, OF matching, and the local `stmpe.h` transport contract.

## Integration Points

The driver supports STMPE610, 801, 811, 1601, 2401, and 2403 over SPI. All child devices, nested IRQ behavior, regulators, and variant management are owned by `stmpe.c`; this file only supplies transport callbacks.

## Risks

Block writes iterate from the end of the provided value buffer while incrementing the register, which is transport-specific and must match STMPE SPI ordering expectations. `spi_init()` logs but does not fail if `spi_setup()` fails. OF match entries do not carry data, so SPI ID matching must provide the actual part number.

## Test/Build Signals

Build signals include successful SPI and STMPE core linkage. Runtime tests should cover the 1 MHz speed rejection, single-byte read/write ordering, block transfer behavior, STMPE811 SPI config writes, and common core probe/remove for each supported SPI ID.
