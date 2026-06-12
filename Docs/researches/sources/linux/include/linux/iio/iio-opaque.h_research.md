# Research: sources/linux/include/linux/iio/iio-opaque.h

## Purpose
Holds the private IIO core representation that backs public `struct iio_dev` objects without exposing all internals to drivers.

## Important APIs/Data Structures
`struct iio_dev_opaque` stores event interfaces, buffer lists, channel attributes, debugfs dentries, chrdev state, scan-byte metadata, clock id, flags, and attached buffers. `to_iio_dev_opaque()` converts from the public device to the containing opaque object.

Structures: `struct iio_dev_opaque`.
Representative macros/constants: `_INDUSTRIAL_IO_OPAQUE_H_`, `to_iio_dev_opaque`.

## Control Flow
The IIO core allocates the opaque wrapper, exposes only the embedded public device to drivers, and uses this private state during registration, buffer setup, event handling, and teardown.

## Dependencies
- Configuration gates observed: `CONFIG_DEBUG_FS`.

## Integration Points
Tightly coupled to `iio.h`, sysfs/event/buffer implementation files, cdev registration, and optional debugfs support.

## Risks
This is not a driver extension point. Out-of-core assumptions about layout or flags would be fragile because the structure represents private core state.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
