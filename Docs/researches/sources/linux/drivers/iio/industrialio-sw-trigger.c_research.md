# Research: sources/linux/drivers/iio/industrialio-sw-trigger.c

## Purpose
- Implements configfs support for software-created IIO triggers.
- Maintains a registry of software trigger types and lets userspace instantiate or destroy triggers by creating/removing configfs groups.

## Important APIs/data structures
- `iio_triggers_group` is the configfs default group under the IIO configfs root.
- `iio_trigger_types_list` and `iio_trigger_types_lock` store registered `struct iio_sw_trigger_type` providers.
- Exported APIs include `iio_register_sw_trigger_type()`, `iio_unregister_sw_trigger_type()`, `iio_get_sw_trigger_type()`, `iio_sw_trigger_create()`, and `iio_sw_trigger_destroy()`.
- Configfs callbacks are `trigger_make_group()` and `trigger_drop_group()`, grouped through `trigger_ops` and `iio_trigger_type_group_type`.

## Control flow
- A software trigger provider registers a type with `iio_register_sw_trigger_type()`, which rejects duplicate names, adds the type to the list, creates a default configfs group for that type under `triggers`, and rolls back the list insertion if group creation fails.
- Userspace creates a child group below a type group; `trigger_make_group()` calls `iio_sw_trigger_create()`, which finds the type, pins the provider module, and calls the provider `probe(name)` callback.
- Userspace removes the child group; `trigger_drop_group()` calls `iio_sw_trigger_destroy()`, which calls the provider `remove()` callback and drops the module reference.
- Module initialization registers the top-level `triggers` group under `iio_configfs_subsys.su_group`; module exit unregisters it.
- Provider unregister removes the type from the list and unregisters its default group.

## Dependencies
- Depends on configfs, IIO configfs root support, list/mutex primitives, module reference counting, allocation, and `<linux/iio/sw_trigger.h>`.
- Provider behavior is supplied by `struct iio_sw_trigger_type` callbacks and owner module fields.

## Integration points
- Requires the root IIO configfs subsystem from `industrialio-configfs.c`.
- Software trigger modules register their type here and expose userspace creation under `/config/iio/triggers/<type>/<name>`.
- Created software triggers then integrate with the normal IIO trigger core, which registers trigger devices and exposes them for `current_trigger` selection.

## Risks
- Type lookup ignores the `len` argument and uses full string comparison, so names must be NUL-terminated and unambiguous.
- Only provider module references protect callback lifetimes; provider `probe()` and `remove()` must manage the created trigger object's own lifetime correctly.
- Configfs mkdir failure paths rely on returning `ERR_CAST()` of failed probe results to userspace; provider errors must be meaningful.
- Unregistering a type while configfs instances exist depends on configfs lifetime rules and provider cleanup correctness.

## Test/build signals
- Build should export the software trigger APIs and link against IIO configfs symbols.
- Runtime tests should verify `/config/iio/triggers` creation, type registration/unregistration, duplicate type rejection, list rollback on default-group failure, mkdir/rmdir lifecycle, module pinning, and provider probe/remove error propagation.
- Integration tests should create a software trigger, confirm it appears in the trigger core registry, attach it to an IIO device through `current_trigger`, and remove it cleanly.
