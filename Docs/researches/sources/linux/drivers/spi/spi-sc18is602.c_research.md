# Research: sources/linux/drivers/spi/spi-sc18is602.c

## Purpose

This file implements a SPI host controller backed by the NXP SC18IS602/602B/603 I2C-to-SPI bridge. It converts SPI messages into I2C command and data transactions to the bridge, including bridge mode programming and optional reset GPIO handling.

## Important APIs and Data Structures

- `struct sc18is602` stores the SPI controller, device, cached bridge control byte, oscillator frequency, selected SPI speed, I2C client, chip ID, fixed transfer buffer, queued TX length, RX index, and optional reset GPIO.
- `sc18is602_transfer_one()` is a `transfer_one_message` callback rather than a per-transfer callback because the bridge maps one I2C transaction to one complete SPI CS assertion window.
- `sc18is602_setup_transfer()` maps SPI mode and requested speed to bridge control bits and writes command `0xf0` when the cached control byte changes.

## Control Flow

Probe verifies I2C functionality, allocates a SPI host, toggles optional reset, determines bridge variant from match data, sets chip-select count and clock source, fills SPI controller capabilities, and registers the controller.

During a message, each transfer is checked against the fixed 200-byte bridge buffer. TX-only transfers are queued until a read, CS change, or last transfer forces a bridge transaction. RX-only transfers append dummy bytes to generate SPI clocks. When a transaction is due, the driver waits for bridge readiness by attempting I2C reads, sends the command/data buffer over I2C, then receives enough bytes to copy the requested RX payload.

## Dependencies

The driver depends on the SPI core, I2C core, SMBus byte-data support, optional platform data for SC18IS603 clock frequency, device properties, GPIO consumer reset support, delays, and module device tables.

## Integration Points

I2C IDs and OF compatible strings select the bridge variant. SC18IS602 and SC18IS602B expose four chip selects at the fixed 7.372 MHz clock; SC18IS603 exposes two chip selects and may use a platform/device `clock-frequency`. The SPI controller supports CPOL, CPHA, LSB-first, 8-bit words, and message/transfer size limited to the bridge buffer.

## Risks

The bridge buffer is small and includes a leading I2C command byte, so message composition must honor `SC18IS602_BUFSIZ`. Readiness polling is heuristic: it retries an I2C receive up to ten times with a delay based on transfer length and selected speed. The original SC18IS602 does not support chip select 2, even though the controller advertises four chip selects for the family. No DMA or IRQ path exists.

## Test and Build Signals

The file registers as an I2C driver via `module_i2c_driver(sc18is602_driver)`. Probe checks I2C adapter functionality, reset GPIO acquisition, variant match data, and controller registration. Transfer errors surface as `-ETIMEDOUT`, short I2C send/receive `-EIO`, invalid transfer length, and unsupported chip select.
