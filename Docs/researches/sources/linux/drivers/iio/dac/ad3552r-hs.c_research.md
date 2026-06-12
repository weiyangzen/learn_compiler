# Research: sources/linux/drivers/iio/dac/ad3552r-hs.c

## Purpose
Implements the high-speed AD354x/AD355x DAC platform driver using the IIO backend API for DMA-style buffered output over DSPI/QSPI DDR-capable hardware.

## Important APIs/Data Structures
- `struct ad3552r_hs_state` stores model data, reset GPIO, backend handle, platform bus callbacks, channel scale/offset data, cached config register D, and a mutex.
- Platform callbacks in `struct ad3552r_hs_platform_data` perform bus register read/write and bus IO mode switching.
- Buffer setup ops `ad3552r_hs_buffer_postenable()` and `ad3552r_hs_buffer_predisable()` transition the device and backend into and out of high-speed streaming mode.
- Debugfs files expose backend data source selection between normal external data and internal ramp.

## Control Flow
Probe gets platform data and backend, enables the backend, sets IIO channel metadata, requests a backend buffer, runs device setup, registers the IIO device, initializes the mutex, and creates debugfs entries. Setup resets the chip, disables backend DDR, forces single-instruction SPI SDR mode, runs scratch-pad tests, caches config D, reads product ID, clears reset status, configures reference and drive strength, then parses child channel range or custom gain settings. Buffer postenable validates the active scan mask, configures streaming loop length, enables target DDR, switches target and bus into DSPI/QSPI, sets backend transfer address and format, and enables backend streaming. Predisable unwinds streaming, bus mode, DDR, and single-instruction mode.

## Dependencies
Depends on IIO backend, IIO buffer, platform device, debugfs, GPIO, device properties, and shared AD3552R helpers from `ad3552r-common.c`/`ad3552r.h`.

## Integration Points
The platform device must provide backend operations and model match data. The driver imports `IIO_BACKEND` and `IIO_AD3552R` namespaces. It exposes two voltage output channels and uses backend buffers rather than a local SPI controller for high-speed data.

## Risks
DDR mode does not allow reads, so cached `config_d` and ordered unwind paths are critical. The setup has a likely suspicious sequence where `ad3552r_get_ref_voltage()` writes `val` but the next line assigns `val = ret`, which makes reference selection depend on return code rather than parsed value. Probe initializes the mutex after device registration, while debugfs and file ops use it; ordering should be scrutinized. Streaming setup must follow strict bus/target mode ordering or register access can become invalid.

## Test/Build Signals
Build requires `CONFIG_AD3552R_HS`, `IIO_BACKEND`, and the shared AD3552R library. Runtime signals include backend acquisition/enabling, scratch-pad test success, product ID read, successful buffer enable/disable transitions, debugfs data source switching, and correct sample frequency reporting.
