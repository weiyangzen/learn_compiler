# Research: sources/linux/drivers/staging/greybus/spilib.h

## Purpose
This header declares the public interface for the Greybus SPI library used by Greybus SPI protocol drivers.

## Important APIs/Data Structures
`struct spilib_ops` contains optional hardware lifecycle hooks: `prepare_transfer_hardware()` and `unprepare_transfer_hardware()`. The exported functions are `gb_spilib_master_init(struct gb_connection *, struct device *, struct spilib_ops *)` and `gb_spilib_master_exit(struct gb_connection *)`.

## Control Flow
The header does not implement control flow, but it defines the call contract used by `spi.c`: create and enable a Greybus connection, call `gb_spilib_master_init()` to register a Linux SPI controller, then call `gb_spilib_master_exit()` before disabling and destroying the connection.

## Dependencies
It forward-declares `struct device` and `struct gb_connection`, avoiding heavy include dependencies for users of the library API.

## Integration Points
The integration point is between a Greybus gbphy protocol driver and `spilib.c`. Optional `spilib_ops` hooks are surfaced into the Linux SPI controller prepare/unprepare callbacks.

## Risks
The API assumes the connection remains valid for the controller lifetime. Callers must pair init and exit exactly once and must not pass callbacks whose parent device lifetime is shorter than the controller.

## Test/Build Signals
Build signals include successful inclusion by both `spi.c` and `spilib.c`, with no incomplete-type misuse. Runtime behavior is validated indirectly by successful `gb_spilib_master_init()` and `gb_spilib_master_exit()` users.
