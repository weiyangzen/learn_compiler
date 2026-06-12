# Research: sources/linux/include/linux/iio/hw-consumer.h

## Purpose
Declares the IIO hardware-consumer API for devices that need to enable or disable provider-side IIO hardware resources without manually managing individual channels.

## Important APIs/Data Structures
`iio_hw_consumer_alloc()`, `devm_iio_hw_consumer_alloc()`, `iio_hw_consumer_free()`, `iio_hw_consumer_enable()`, and `iio_hw_consumer_disable()` operate on opaque `struct iio_hw_consumer` handles.

Structures: `struct iio_hw_consumer`.
Representative macros/constants: `LINUX_IIO_HW_CONSUMER_H`.
Representative prototypes/inlines: `void iio_hw_consumer_free(struct iio_hw_consumer *hwc);`; `int iio_hw_consumer_enable(struct iio_hw_consumer *hwc);`; `void iio_hw_consumer_disable(struct iio_hw_consumer *hwc);`.

## Control Flow
A consumer allocates a handle for its device, enables hardware-backed IIO resources around active use, disables them when idle, and frees the handle unless using devres.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Connects consumer drivers to provider mappings in the IIO core and device-managed cleanup infrastructure.

## Risks
The handle is opaque, so lifecycle ordering matters. Double disable/free or enabling before provider mappings exist will surface as runtime errors rather than compile-time failures.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
