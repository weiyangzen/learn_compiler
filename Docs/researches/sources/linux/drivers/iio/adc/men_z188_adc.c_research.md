# Research: sources/linux/drivers/iio/adc/men_z188_adc.c

## Purpose
This file implements an IIO direct-mode driver for the MEN 16z188 MCB ADC core. It exposes eight voltage channels backed by memory-mapped registers and configures the core for automatic voltage-mode channel operation.

## Important APIs/data structures
- `struct z188_adc` stores the requested memory resource and mapped base address.
- `z188_adc_iio_channels` defines eight indexed `IIO_VOLTAGE` channels with raw data.
- `ADC_DATA()` extracts sample bits from the register value, while `ADC_OVR()` checks the oversampling/error flag.
- `men_z188_config_channels()` enables automatic mode and programs each channel for voltage mode with gain bits cleared.
- `z188_iio_read_raw()` reads a channel register and returns `-EIO` on oversampling error.

## Control flow
Probe allocates the IIO device, requests the MCB memory resource named `z188-adc`, maps it, configures channel registers, stores driver data, and registers the IIO device. Remove unregisters IIO, unmaps the base address, and releases the MCB memory resource.

Raw reads compute the per-channel register offset as `channel * 4`, read a 16-bit value, check the oversampling flag, decode the sample, and return it as an integer.

## Dependencies
The driver depends on the MCB bus, I/O memory mapping, IIO direct mode, module MCB registration, and namespace import `MCB`.

## Integration points
It binds to MCB device ID `0xbc`. Userspace sees `z188-adc` with eight voltage raw attributes. The hardware register layout is expected to provide per-channel registers from the mapped base and a control register at offset `0x40`.

## Risks
The code manually manages `mcb_request_mem()`, `ioremap()`, `iio_device_register()`, and cleanup rather than using devm wrappers, so error paths must stay correct. `ADC_DATA()` masks with `0x7ffffc` after a 16-bit read into `u16`, which looks wider than the actual read width and should be validated against hardware docs. There is no scale attribute, so userspace must know conversion units externally.

## Test/build signals
Build signals include MCB and IIO compilation with the namespace import. Runtime signals include successful MCB memory request/map, channel configuration writes, IIO registration, raw reads on all eight channels, oversampling-error logging and `-EIO` behavior, and clean resource release on remove.
