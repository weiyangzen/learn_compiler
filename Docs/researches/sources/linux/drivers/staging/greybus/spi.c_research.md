# Research: sources/linux/drivers/staging/greybus/spi.c

## Purpose
This file is the thin Greybus SPI gbphy driver. It binds a Greybus SPI protocol CPort, enables the connection, and delegates SPI controller registration to the shared Greybus SPI library.

## Important APIs/Data Structures
The file uses `struct gbphy_driver`, `struct gbphy_device_id`, `gb_connection_create()`, `gb_connection_enable()`, `gb_spilib_master_init()`, and `gb_spilib_master_exit()`. The file-local `spilib_ops` pointer is passed into the library but is not populated here.

## Control Flow
`gb_spi_probe()` creates a Greybus connection from the bundle and CPort descriptor, enables it, initializes the SPI master through `gb_spilib_master_init()`, stores the connection in gbphy driver data, and drops runtime PM usage. `gb_spi_remove()` resumes the gbphy if needed, unregisters the SPI controller through the library, disables the connection, and destroys it.

## Dependencies
It depends on the Greybus core, gbphy helpers, and `spilib.h`. Actual SPI controller behavior is implemented by `spilib.c`; this file provides only transport lifetime management.

## Integration Points
The driver matches `GBPHY_PROTOCOL(GREYBUS_PROTOCOL_SPI)` and registers through `module_gbphy_driver()`. Its primary integration point is `gb_spilib_master_init()`, which creates Linux SPI devices for the remote chip selects.

## Risks
Because `spilib_ops` is always NULL in this file, hardware prepare/unprepare hooks are not provided. Probe failure paths must keep connection enable/destroy order correct. Runtime PM handling assumes the core has an active reference at probe entry.

## Test/Build Signals
Build success requires `spilib.h` and the Greybus gbphy APIs. Runtime signals include successful Greybus connection enablement, SPI controller registration from `spilib.c`, and proper cleanup without leaked connections on probe errors or removal.
