# Research: sources/linux/drivers/iio/pressure/mpl115_spi.c

## Purpose
This file provides SPI transport operations for MPL115A1 sensors while relying on the shared MPL115 core for calibration, compensation, IIO registration, and PM.

## Important APIs/Data Structures
`struct mpl115_spi_buf` holds reusable transmit and receive buffers. `MPL115_SPI_READ()` and `MPL115_SPI_WRITE()` encode register addresses. `mpl115_spi_ops` provides the core's `init`, `read`, and `write` callbacks.

## Control Flow
Probe obtains the SPI id and calls `mpl115_probe()`. During core initialization, `mpl115_spi_init()` allocates the shared transfer buffer and stores it as SPI driver data. Reads issue a 4-byte transfer that requests two consecutive registers and assembles the returned word from delayed response bytes. Writes issue a 2-byte command/value transfer.

## Dependencies
The file depends on SPI core APIs, managed allocation, module helpers, and `mpl115.h`. Runtime PM operations are shared from the core.

## Integration Points
The SPI id is `mpl115`, the driver name is `mpl115`, and the module imports `IIO_MPL115`. The shared buffer in SPI driver data is used by every core callback invocation.

## Risks
No SPI mode or speed is enforced here, so board setup must match the sensor. The reusable transfer buffer assumes serialized access by the core mutex; concurrent use outside that path would corrupt transfers.

## Test/Build Signals
Build with SPI and MPL115 core enabled. Runtime validation should confirm coefficient reads over the two-command SPI read sequence, conversion writes, direct IIO pressure reads, and optional shutdown GPIO PM interactions inherited from the core.

