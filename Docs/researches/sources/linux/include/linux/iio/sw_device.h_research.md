# Research: sources/linux/include/linux/iio/sw_device.h

## Purpose
Declares the software IIO device framework for creating IIO devices backed by software modules rather than physical buses.

## Important APIs/Data Structures
`struct iio_sw_device_ops` contains probe/remove callbacks, `struct iio_sw_device` tracks name, module ownership, device pointer, and private data. Registration, unregister, create, destroy, and module helper macros are declared.

Structures: `struct iio_sw_device_ops`, `struct iio_sw_device_type`, `struct iio_sw_device`.
Representative macros/constants: `__IIO_SW_DEVICE`, `module_iio_sw_device_driver`.
Representative prototypes/inlines: `int (*remove)(struct iio_sw_device *);`; `int iio_register_sw_device_type(struct iio_sw_device_type *dt);`; `void iio_unregister_sw_device_type(struct iio_sw_device_type *dt);`; `void iio_sw_device_destroy(struct iio_sw_device *);`; `config_group_init_type_name(&d->group, name, type);`.

## Control Flow
A software device type registers ops; users create an instance by name; probe returns an IIO device; destroy/remove unwinds the instance and module reference.

## Dependencies
- Direct includes: `linux/module.h`, `linux/device.h`, `linux/iio/iio.h`, `linux/configfs.h`.
- Configuration gates observed: `CONFIG_CONFIGFS_FS`.

## Integration Points
Used by configfs or other control paths that instantiate synthetic IIO devices.

## Risks
Module ownership and created-device lifetime must remain aligned. Incorrect remove handling can leave software devices visible after backing code is gone.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
