# Research: sources/linux/include/linux/iio/iio.h

## Purpose
Defines the central in-kernel Industrial I/O device, channel, callback, and registration contract used by IIO sensor and converter drivers.

## Important APIs/Data Structures
Important types include `struct iio_dev`, `struct iio_info`, `struct iio_chan_spec`, `struct iio_scan_type`, `struct iio_event_spec`, `struct iio_enum`, `struct iio_mount_matrix`, and `enum iio_shared_by`. It also declares device allocation/registration, channel access helpers, buffer/event helpers, enum/mount-matrix helpers, and many channel-construction macros.

Structures: `struct fwnode_reference_args`, `struct iio_chan_spec`, `struct iio_dev`, `struct iio_chan_spec_ext_info`, `struct iio_enum`, `struct iio_mount_matrix`, `struct iio_event_spec`, `struct iio_scan_type`, `struct iio_val_int_plus_micro`, `struct iio_trigger`, `struct iio_info`, `struct iio_buffer_setup_ops`.
Enums: `enum iio_shared_by`, `enum iio_endian`.
Representative macros/constants: `_INDUSTRIAL_IO_H_`, `IIO_ENUM`, `IIO_ENUM_AVAILABLE`, `IIO_MOUNT_MATRIX`, `IIO_CHAN_SOFT_TIMESTAMP`, `INDIO_DIRECT_MODE`, `INDIO_BUFFER_TRIGGERED`, `INDIO_BUFFER_SOFTWARE`, `INDIO_BUFFER_HARDWARE`, `INDIO_EVENT_TRIGGERED`, `INDIO_HARDWARE_TRIGGERED`, `INDIO_ALL_BUFFER_MODES`, `INDIO_ALL_TRIGGERED_MODES`, `INDIO_MAX_RAW_ELEMENTS`, `iio_device_register`, `devm_iio_device_register`, `iio_device_release_direct`, `iio_device_release_buffer_mode`.
Representative prototypes/inlines: `int (*set)(struct iio_dev *, const struct iio_chan_spec *, unsigned int);`; `int (*get)(struct iio_dev *, const struct iio_chan_spec *);`; `int iio_read_mount_matrix(struct device *dev, struct iio_mount_matrix *matrix);`; `(chan->info_mask_shared_by_all & BIT(type));`; `(chan->info_mask_shared_by_all_available & BIT(type));`; `s64 iio_get_time_ns(const struct iio_dev *indio_dev);`; `int (*hwfifo_set_watermark)(struct iio_dev *indio_dev, unsigned int val);`; `int (*preenable)(struct iio_dev *);`; `int (*postenable)(struct iio_dev *);`; `int (*predisable)(struct iio_dev *);`.

## Control Flow
A driver allocates an `iio_dev`, fills channel specs and `iio_info` callbacks, registers the device, then services sysfs reads/writes, event configuration, direct reads, and optional buffered capture through core callbacks.

## Dependencies
- Direct includes: `linux/align.h`, `linux/device.h`, `linux/cdev.h`, `linux/cleanup.h`, `linux/compiler_types.h`, `linux/minmax.h`, `linux/slab.h`, `linux/iio/types.h`.
- Configuration gates observed: `CONFIG_ACPI`, `CONFIG_DEBUG_FS`.

## Integration Points
This header is the hub for IIO drivers and includes `linux/iio/types.h` while depending on device, cdev, cleanup, alignment, and memory allocation infrastructure.

## Risks
Most fields are consumed by generic IIO core code. Incorrect info masks, scan indices, scan type sizes, callback return formats, or registration lifecycle can create ABI-visible sysfs errors or corrupted buffer layouts.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
