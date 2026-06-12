# Research: sources/linux/drivers/iio/adc/ad7606_bus_iface.h

## Purpose
`ad7606_bus_iface.h` defines a small platform-data bridge used by AD7606 bus-interface code that is backed by an IIO backend. It lets a platform provide bus register read/write hooks for a backend-managed parallel interface.

## Important APIs and Data Structures
The only structure is `struct ad7606_platform_data`, with `bus_reg_read()` and `bus_reg_write()` function pointers. Both functions receive an `iio_backend *`; reads take a register and output pointer, and writes take a register/value pair.

## Control Flow
The parallel bus driver retrieves this structure through `st->dev->platform_data`. Its backend bus ops call `pdata->bus_reg_read(st->back, addr, &val)` and `pdata->bus_reg_write(st->back, addr, val)` when the common AD7606 core needs software-mode register access through a backend-managed bus.

## Dependencies
The header forward-declares `struct iio_backend` and otherwise depends only on basic C types being available from including files. It is private to the driver area and does not define device matching or module metadata.

## Integration Points
`ad7606_par.c` includes this header to implement `ad7606_par_bus_reg_read()` and `ad7606_par_bus_reg_write()`. The common core reaches those hooks through `struct ad7606_bus_ops` when using the backend bus configuration.

## Risks
There is no local null check before dereferencing `platform_data` in the parallel backend register helpers, so backend users must provide valid platform data with both callbacks. The contract also assumes backend register semantics match the AD7606 core's expectations for software-mode configuration.

## Test and Build Signals
Build coverage is limited to the parallel frontend including this header. Runtime validation requires a platform using `io-backends` plus platform data that exercises debugfs register access or software-mode register writes through the backend callbacks.
