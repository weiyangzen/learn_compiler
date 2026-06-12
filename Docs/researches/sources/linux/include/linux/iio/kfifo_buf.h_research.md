# Research: sources/linux/include/linux/iio/kfifo_buf.h

## Purpose
Declares the kfifo-backed IIO buffer allocation and device-managed setup API.

## Important APIs/Data Structures
`iio_kfifo_allocate()`, `iio_kfifo_free()`, `devm_iio_kfifo_buffer_setup_ext()`, and the convenience `devm_iio_kfifo_buffer_setup()` macro operate on `struct iio_buffer` and setup ops.

Structures: `struct iio_buffer`, `struct iio_buffer_setup_ops`, `struct iio_dev`, `struct iio_dev_attr`, `struct device`.
Representative macros/constants: `__LINUX_IIO_KFIFO_BUF_H__`, `devm_iio_kfifo_buffer_setup`.
Representative prototypes/inlines: `void iio_kfifo_free(struct iio_buffer *r);`.

## Control Flow
Drivers allocate or set up a kfifo buffer, attach setup operations and optional attributes, then let IIO buffer code move scan data between producers and userspace.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Used by IIO drivers that need buffered capture without custom buffer implementation, often alongside triggers or poll functions.

## Risks
The buffer setup must match channel scan layout from `iio.h`. Missing cleanup outside devm paths or mismatched setup ops can leak buffers or expose broken scan data.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
