# Research: sources/linux/include/linux/iio/sysfs.h

## Purpose
Defines helper structures and macros for declaring IIO sysfs attributes.

## Important APIs/Data Structures
`struct iio_dev_attr` extends `device_attribute` with an address field; `struct iio_const_attr` provides constant strings. Macros create read-only, write-only, read-write, named, constant, sampling-frequency, integration-time, temperature raw/offset/scale attributes.

Structures: `struct iio_buffer`, `struct iio_chan_spec`, `struct iio_dev_attr`, `struct iio_const_attr`.
Representative macros/constants: `_INDUSTRIAL_IO_SYSFS_H_`, `to_iio_dev_attr`, `to_iio_const_attr`, `IIO_ATTR`, `IIO_ATTR_RO`, `IIO_ATTR_WO`, `IIO_ATTR_RW`, `IIO_DEVICE_ATTR`, `IIO_DEVICE_ATTR_RO`, `IIO_DEVICE_ATTR_WO`, `IIO_DEVICE_ATTR_RW`, `IIO_DEVICE_ATTR_NAMED`, `IIO_CONST_ATTR`, `IIO_CONST_ATTR_NAMED`, `IIO_STATIC_CONST_DEVICE_ATTR`, `IIO_DEV_ATTR_SAMP_FREQ`, `IIO_DEV_ATTR_SAMP_FREQ_AVAIL`, `IIO_CONST_ATTR_SAMP_FREQ_AVAIL`.

## Control Flow
Drivers declare static attributes with these macros; IIO/core sysfs code exposes them under the device; callbacks use `address` to select registers or logical attributes.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Used with `struct attribute_group` and IIO device registration to publish driver-specific ABI files.

## Risks
Sysfs attribute names are ABI. Incorrect modes, callback signatures, or constant strings can expose misleading or unwritable controls.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
