# Research: sources/linux/drivers/iio/industrialio-configfs.c

## Purpose
- Provides the root configfs subsystem for Industrial I/O objects.
- Creates the top-level configfs directory named `iio` so software devices and software triggers can register default groups beneath it.

## Important APIs/data structures
- `iio_root_group_type` is the root `config_item_type` with module ownership.
- `iio_configfs_subsys` is the exported `struct configfs_subsystem` whose root group is named `iio` and whose mutex is statically initialized.
- `iio_configfs_init()` initializes the root group and registers the subsystem.
- `iio_configfs_exit()` unregisters the subsystem.

## Control flow
- Module initialization calls `config_group_init(&iio_configfs_subsys.su_group)` and then `configfs_register_subsystem(&iio_configfs_subsys)`.
- Module exit calls `configfs_unregister_subsystem(&iio_configfs_subsys)`.
- Other IIO configfs users import `iio_configfs_subsys` and register child groups under `iio_configfs_subsys.su_group`.

## Dependencies
- Depends on Linux configfs, module/init, kmod, allocation headers, and `<linux/iio/configfs.h>`.
- Requires configfs support and any child IIO software-device or software-trigger module to respect configfs group lifetimes.

## Integration points
- `industrialio-sw-device.c` registers a `devices` default group under this root.
- `industrialio-sw-trigger.c` registers a `triggers` default group under this root.
- Userspace creates and removes configfs items below `/config/iio/...` after configfs is mounted.

## Risks
- This file is small, but it is the shared root for multiple configfs clients; unloading order matters if child groups are still registered.
- The subsystem exports a mutable global object, so child modules must coordinate through configfs APIs rather than directly manipulating internals.
- Failure to register the root subsystem prevents all IIO configfs software object creation.

## Test/build signals
- Build should export `iio_configfs_subsys` and compile with configfs enabled.
- Runtime signal is the presence of the `iio` root under mounted configfs after module load.
- Child software device/trigger tests indirectly validate this file by successfully creating their default groups below the root and cleaning them up on unload.
