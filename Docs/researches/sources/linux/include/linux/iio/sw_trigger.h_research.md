# Research: sources/linux/include/linux/iio/sw_trigger.h

## Purpose
Declares the software IIO trigger framework for trigger types implemented in software.

## Important APIs/Data Structures
`struct iio_sw_trigger_ops`, `struct iio_sw_trigger`, registration/unregistration, create/destroy helpers, and module registration macros mirror the software-device API for trigger objects.

Structures: `struct iio_sw_trigger_ops`, `struct iio_sw_trigger_type`, `struct iio_sw_trigger`.
Representative macros/constants: `__IIO_SW_TRIGGER`, `module_iio_sw_trigger_driver`.
Representative prototypes/inlines: `int (*remove)(struct iio_sw_trigger *);`; `int iio_register_sw_trigger_type(struct iio_sw_trigger_type *tt);`; `void iio_unregister_sw_trigger_type(struct iio_sw_trigger_type *tt);`; `void iio_sw_trigger_destroy(struct iio_sw_trigger *);`; `config_group_init_type_name(&t->group, name, type);`.

## Control Flow
A trigger type registers ops; a named trigger instance is created; probe returns an `iio_sw_trigger` whose embedded IIO trigger can be attached to devices; destroy invokes remove.

## Dependencies
- Direct includes: `linux/module.h`, `linux/device.h`, `linux/iio/iio.h`, `linux/configfs.h`.
- Configuration gates observed: `CONFIG_CONFIGFS_FS`.

## Integration Points
Works with `trigger.h` and consumer drivers that bind IIO devices to software-generated trigger events.

## Risks
Trigger names and module lifetimes are external contracts. Leaking the embedded trigger or failing to unregister ops can leave dangling trigger references.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
