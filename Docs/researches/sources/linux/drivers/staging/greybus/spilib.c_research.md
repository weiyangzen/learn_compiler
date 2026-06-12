# Research: sources/linux/drivers/staging/greybus/spilib.c

## Purpose
This file implements the shared Greybus SPI controller library. It maps the Linux SPI controller/message model onto Greybus SPI protocol operations, discovers remote controller and device configuration, and registers Linux SPI devices for each remote chip select.

## Important APIs/Data Structures
The core state is `struct gb_spilib`, which tracks the Greybus connection, parent device, current SPI transfer range, offsets for split transfers, timeout, controller mode/flags, bits-per-word mask, chip-select count, and speed limits. Public APIs are `gb_spilib_master_init()` and `gb_spilib_master_exit()`. SPI integration uses `spi_alloc_host()`, `spi_register_controller()`, `spi_new_device()`, and controller callbacks such as `transfer_one_message`.

## Control Flow
Initialization fetches `GB_SPI_TYPE_MASTER_CONFIG`, fills the `spi_controller`, registers it, then queries each chip select through `GB_SPI_TYPE_DEVICE_CONFIG` and instantiates `spidev`, `spi-nor`, or a returned modalias. For each SPI message, `gb_spi_transfer_one_message()` repeatedly calls `gb_spi_operation_create()` to pack as many descriptors and TX bytes as fit in one Greybus operation, sends it with a computed timeout, decodes RX bytes, advances offsets, and finalizes the SPI message.

## Dependencies
It depends on Greybus operation APIs, Linux SPI core, endian/bit helpers, allocation helpers, and optional `spilib_ops` hardware callbacks.

## Integration Points
`spi.c` calls this library for Greybus SPI gbphy instances. Remote devices become ordinary Linux SPI devices under the registered controller. Greybus protocol types used here are `MASTER_CONFIG`, `DEVICE_CONFIG`, and `TRANSFER`.

## Risks
Payload packing is complex and sensitive to off-by-one and symmetry handling for write/read transfers. `msg->state` uses sentinel pointer values, so accidental collisions or misuse would be hard to debug. Device creation trusts remote modalias/configuration. Timeout calculation depends on `xfer->speed_hz` being valid.

## Test/Build Signals
Build signals are exported GPL symbols resolving for the Greybus SPI module and successful SPI core compilation. Runtime signals include successful controller registration, remote chip-select devices appearing, split transfers completing with correct `actual_length`, and RX buffers matching expected SPI device responses.
