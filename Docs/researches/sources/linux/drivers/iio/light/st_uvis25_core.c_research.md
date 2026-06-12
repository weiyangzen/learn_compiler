# Research: sources/linux/drivers/iio/light/st_uvis25_core.c

## Purpose
This file is the transport-independent core for the STMicroelectronics UVIS25 UV index sensor. It exposes a processed UV index channel, supports direct one-shot reads, optional IRQ-triggered buffering, sensor initialization, and shared suspend/resume.

## Important APIs/data structures
The core uses `struct st_uvis25_hw` from the header for regmap, trigger, enabled state, and IRQ. `st_uvis25_channels` defines one `IIO_UVINDEX` processed channel plus a soft timestamp. `st_uvis25_info` supplies `read_raw`. Buffer support is defined by `st_uvis25_buffer_ops`, `st_uvis25_buffer_handler_thread()`, and `devm_iio_triggered_buffer_setup()`.

## Control flow
`st_uvis25_probe()` allocates the IIO device, stores driver data, validates the WHOAMI register, fills channel and info metadata, boots/configures the sensor, optionally allocates buffer and trigger support when an IRQ is present, and registers the device. Direct reads claim direct mode, mask the IRQ if present, enable the sensor, wait for a one-shot conversion, disable it, read the output register, then unmask the IRQ. The threaded IRQ handler checks the status data-available bit and polls the IIO trigger. The buffer handler reads the UV output register, packs it with a timestamp, pushes it to IIO buffers, and notifies trigger completion.

## Dependencies
The core depends on regmap, IIO core, IIO triggers, triggered buffers, IRQ helpers, PM helpers, and delay routines. It is transport-neutral and expects the bus layer to supply a regmap with the correct read/write flags.

## Integration points
`st_uvis25_probe()` and `st_uvis25_pm_ops` are exported in namespace `IIO_UVIS25` for use by the I2C and SPI files. The IIO interface is direct mode by default and gains buffered trigger support only when an IRQ is provided.

## Risks
One-shot reads sleep for a fixed 1500 ms and temporarily disable the IRQ to avoid a stuck data-ready line, so latency is high and IRQ handling must be restored correctly. Trigger allocation only accepts high/rising or low/falling IRQ polarity; unsupported firmware IRQ types fail probe for IRQ-backed operation. Suspend clears ODR unconditionally, while resume restores it only if `hw->enabled` was true.

## Test/build signals
Build signals include `EXPORT_SYMBOL_NS(st_uvis25_probe, "IIO_UVIS25")`, `EXPORT_NS_SIMPLE_DEV_PM_OPS(...)`, and GPL metadata. Runtime tests should cover WHOAMI mismatch, direct processed reads, IRQ polarity handling, triggered buffer capture, suspend/resume with enabled and disabled states, and bus-front-end linkage.
