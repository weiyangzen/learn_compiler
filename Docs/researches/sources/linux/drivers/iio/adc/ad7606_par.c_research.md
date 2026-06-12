# Research: sources/linux/drivers/iio/adc/ad7606_par.c

## Purpose
`ad7606_par.c` is the platform/parallel-interface frontend for the AD7606 family core. It handles memory-mapped 8-bit or 16-bit parallel sample reads, optional first-data alignment checking, optional IIO backend setup, platform/OF matching, and calls the shared `ad7606_probe()`.

## Important APIs and Data Structures
The file defines three bus-op sets: `ad7606_par16_bops`, `ad7606_par8_bops`, and backend-oriented `ad7606_bi_bops`. The parallel block readers use `insw()` or `insb()` against `st->base_address`. Backend operations use `iio_backend_chan_enable()`, `iio_backend_chan_disable()`, `devm_iio_backend_get()`, `devm_iio_backend_request_buffer()`, and `iio_backend_data_format_set()`.

## Control Flow
`ad7606_par_probe()` obtains chip info from firmware match data or platform IDs. If firmware declares `io-backends`, it calls `ad7606_probe()` with no IRQ/base address and backend bus ops. Otherwise it obtains the platform IRQ and memory resource, maps the I/O region, chooses 16-bit reads when the resource size is greater than one byte and 8-bit reads otherwise, and enters the common probe.

During reads, the optional `gpio_frstdata` line is checked after the first sample. If first-data is not asserted when expected, the frontend resets the ADC and returns `-EIO` to recover from possible bus misalignment.

## Dependencies
This frontend depends on platform devices, I/O port helpers, GPIO consumers, firmware properties, IIO backend support, and the common AD7606 core/header. Backend register access also depends on `struct ad7606_platform_data` from `ad7606_bus_iface.h`.

## Integration Points
The platform ID table and OF match table map AD7605/AD7606/AD7606B/AD7606C/AD7607/AD7608/AD7609 compatibles to chip descriptors exported by `ad7606.c`. The bus op selected here determines how the core reads samples and, for backend mode, how scan masks and register accesses are routed.

## Risks
Backend register helpers assume valid platform data. Resource-size-based 8-bit versus 16-bit selection is simple and depends on platform resource definition. First-data recovery resets the device on alignment failure, which is correct for recovery but disruptive to active acquisition.

## Test and Build Signals
The module is registered with `module_platform_driver(ad7606_driver)` and imports the `IIO_AD7606` namespace through common symbols. Test signals include successful platform probe, direct raw reads, triggered buffers, first-data error recovery, backend buffer operation, and scan-mask enable/disable behavior.
