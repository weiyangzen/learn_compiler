# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_spi_device.c

## Purpose
Implements the CXD2880 SPI abstraction on top of the Linux SPI core.

## Important APIs/Data Structures
Static callbacks `cxd2880_spi_device_write()` and `cxd2880_spi_device_write_read()` wrap `spi_sync()` and `spi_write_then_read()`. `cxd2880_spi_device_initialize()` configures mode, speed, and 8-bit words. `cxd2880_spi_device_create_spi()` fills `struct cxd2880_spi` callbacks and stores the `struct cxd2880_spi_device` in `user`.

## Control Flow
Write validates pointers and nonzero size, builds one `spi_transfer`, submits it synchronously, and maps SPI errors to `-EIO`. Write-read validates TX/RX buffers and sizes, then uses `spi_write_then_read()`. Initialization maps CXD2880 mode enum values to Linux `SPI_MODE_*`, calls `spi_setup()`, and reports invalid mode/setup as `-EINVAL`.

## Dependencies
Uses `<linux/spi/spi.h>` and `cxd2880_spi_device.h`.

## Integration Points
This is the Linux bus backend used before `cxd2880_io_spi_create()` installs register I/O callbacks.

## Risks
The code assumes `spi_device->spi` is valid before initialization. It maps all negative SPI transfer failures to `-EIO`, losing detailed bus error codes.

## Test/Build Signals
Build requires SPI core APIs. Runtime signals include successful `spi_setup()`, clean synchronous transfers, and failure propagation when the bus rejects commands.
