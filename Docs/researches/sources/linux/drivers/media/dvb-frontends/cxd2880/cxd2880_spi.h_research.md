# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_spi.h

## Purpose
Defines a small bus-neutral SPI operation abstraction for CXD2880 register transport.

## Important APIs/Data Structures
`enum cxd2880_spi_mode` represents SPI modes 0 through 3. `struct cxd2880_spi` contains optional `read`, required-style `write`, `write_read`, flags, and a `user` pointer for implementation-specific storage.

## Control Flow
No runtime logic is in the header. Concrete adapters populate the function pointers, and `cxd2880_devio_spi.c` invokes `write()` and `write_read()` to transmit CXD2880 command frames.

## Dependencies
Includes `cxd2880_common.h` for kernel types.

## Integration Points
`cxd2880_spi_device.c` implements this abstraction using Linux `spi_device`; `cxd2880_devio_spi.c` consumes it to create `cxd2880_io`.

## Risks
The `read` callback may be `NULL` for the Linux SPI implementation because the protocol uses write-read commands. Consumers must not assume all callbacks are populated.

## Test/Build Signals
Compile checks validate function pointer signatures. Runtime validation is successful SPI setup and command response through `write_read()`.
