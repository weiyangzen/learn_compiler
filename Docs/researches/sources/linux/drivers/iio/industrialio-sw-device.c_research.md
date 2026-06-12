# Research: sources/linux/drivers/iio/industrialio-sw-device.c

## Purpose
- Implements configfs support for software-created IIO devices.
- Maintains a registry of software device types and lets userspace instantiate or destroy devices by creating/removing configfs groups.

## Important APIs/data structures
- `iio_devices_group` is the configfs default group under the IIO configfs root.
- `iio_device_types_list` and `iio_device_types_lock` store registered `struct iio_sw_device_type` providers.
- Exported APIs include `iio_register_sw_device_type()`, `iio_unregister_sw_device_type()`, `iio_get_sw_device_type()`, `iio_sw_device_create()`, and `iio_sw_device_destroy()`.
- Configfs callbacks are `device_make_group()` and `device_drop_group()`, grouped through `device_ops` and `iio_device_type_group_type`.

## Control flow
- A software device provider registers a type with `iio_register_sw_device_type()`, which rejects duplicate names, adds the type to the list, and creates a default configfs group for that type under `devices`.
- Userspace creates a child group below a type group; `device_make_group()` calls `iio_sw_device_create()`, which finds the type, increments the provider module reference, and calls the provider `probe(name)` callback.
- Userspace removes the child group; `device_drop_group()` calls `iio_sw_device_destroy()`, which calls the provider `remove()` callback and drops the module reference.
- Module initialization registers the top-level `devices` group under `iio_configfs_subsys.su_group`; module exit unregisters it.
- Provider unregister removes the type from the list and unregisters its default group.

## Dependencies
- Depends on configfs, IIO configfs root support, list/mutex primitives, module reference counting, allocation, and `<linux/iio/sw_device.h>`.
- Provider behavior is supplied through `struct iio_sw_device_type` callbacks and owner module fields.

## Integration points
- Requires `industrialio-configfs.c` to have registered the root `iio` configfs subsystem.
- Software IIO device modules register their type here and expose userspace creation under `/config/iio/devices/<type>/<name>`.
- Created software devices typically use the normal IIO core registration path after provider `probe()` runs.

## Risks
- `iio_register_sw_device_type()` adds the type to the list before configfs group creation and, unlike the trigger version, does not remove it if `configfs_register_default_group()` fails; that can leave a stale registered type on error.
- Type lookup ignores the `len` argument and uses full string comparison, so callers must pass clean NUL-terminated names.
- Module references depend on `try_module_get()` and `module_put()` around provider callbacks; missing owner fields would weaken lifetime protection.
- Configfs object removal must call provider `remove()` exactly once for each successful `probe()`.

## Test/build signals
- Build should export the software device APIs and link against IIO configfs symbols.
- Runtime tests should verify `/config/iio/devices` creation, provider type registration/unregistration, duplicate type rejection, configfs mkdir/rmdir lifecycle, provider module pinning, and cleanup on failed provider `probe()`.
- Error-path tests should specifically cover default-group registration failure because list rollback behavior differs from software triggers.
