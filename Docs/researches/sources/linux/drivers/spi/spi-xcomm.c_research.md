# Research: sources/linux/drivers/spi/spi-xcomm.c

## Purpose
This file implements the Analog Devices AD-FMCOMMS1-EBZ I2C-to-SPI bridge. It registers an SPI controller whose SPI transactions are encoded into short I2C commands and optionally exposes one GPIO output controlled through the same bridge.

## Important APIs/Data Structures
`struct spi_xcomm` stores the backing `i2c_client`, optional `gpio_chip`, cached bridge settings, cached chip-select bitmap, current speed, and a 63-byte command buffer. Bridge commands include `SPI_XCOMM_CMD_UPDATE_CONFIG`, `SPI_XCOMM_CMD_WRITE`, and `SPI_XCOMM_CMD_GPIO_SET`.

Important functions are `spi_xcomm_transfer_one()` for complete message execution, `spi_xcomm_setup_transfer()` for settings validation and mode/speed conversion, `spi_xcomm_sync_config()` for bridge configuration writes, `spi_xcomm_txrx_bufs()` for I2C payload transfer, and `spi_xcomm_gpio_add()` for GPIO registration.

## Control Flow
I2C probe allocates a managed SPI host, initializes bridge private state, advertises 16 chip selects, 8-bit words, CPOL/CPHA/3WIRE modes, half-duplex operation, and installs `transfer_one_message`. It registers the SPI controller, then registers a one-line sleeping GPIO output when GPIOLIB is enabled.

During message execution, the driver asserts the requested chip select in its cached bitmap, iterates all transfers, rejects transfers with length but no TX or RX buffer, and rejects lengths above 62 bytes. It calculates a coarse clock divider against a 48 MHz bridge clock, converts Linux SPI mode bits into bridge setting bits, encodes chip-select change behavior into the settings field, syncs configuration before RX transfers or when settings change, and performs either an I2C write with a command byte plus TX payload or an I2C read into the RX buffer. It updates `actual_length`, executes transfer delays, deasserts chip select unless `cs_change` keeps it active, sets message status, and finalizes the message.

## Dependencies
The driver depends on the I2C core, SPI core message API, optional GPIOLIB, unaligned big-endian stores for bridge config packets, sleeping I2C master send/receive operations, and SPI transfer delay helpers.

## Integration Points
It binds through the I2C device ID `spi-xcomm`. SPI clients see a half-duplex SPI controller with 16 chip selects and only 8-bit words. GPIO consumers may see one output-only GPIO named after the I2C client when GPIOLIB is present.

## Risks
The bridge buffer limits each transfer to 62 bytes, so higher layers must split larger accesses. The controller is half duplex; simultaneous TX/RX transfers are not explicitly supported. Clock selection is coarse, using only divide-by-4, divide-by-16, and divide-by-64 settings. `current_speed` caching is updated before successful config sync, so a failed I2C config write can leave cached state ahead of hardware. There is a duplicated assignment to `bits_per_word_mask`, which is harmless but notable.

## Test/Build Signals
Build coverage needs I2C and SPI, with optional GPIO coverage. Runtime signals include I2C probe registration, SPI child probing through board data or firmware, successful short TX-only and RX-only transfers, correct chip-select behavior across `cs_change`, GPIO output command delivery, and `-EIO` reporting when I2C transfers return short counts.
