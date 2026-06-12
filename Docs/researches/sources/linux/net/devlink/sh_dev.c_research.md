# Research: sources/linux/net/devlink/sh_dev.c

## Purpose
`sh_dev.c` implements shared devlink instances keyed by an identifier string such as a serial number. It lets multiple callers obtain the same devlink instance, share driver private storage, and release it through reference counting.

## Important APIs/Data Structures
- Global `shd_list` stores all shared devlink records.
- Global `shd_mutex` protects `shd_list` and list membership.
- `struct devlink_shd` stores list node, duplicated id string, refcount, private data size, and aligned flexible private data.
- Exported APIs are `devlink_shd_get()`, `devlink_shd_put()`, and `devlink_shd_get_priv()`.

## Control Flow
`devlink_shd_get()` locks the global mutex and looks up an id. If missing, it allocates a devlink with enough private space for `struct devlink_shd` plus caller private data, duplicates the id, initializes refcount, registers the devlink under its own lock, and appends it to the global list. If an existing id is found, it verifies that ops, private size, and driver pointer match the original caller's values, increments the refcount, and returns the existing devlink. Mismatches warn and return `NULL`.

`devlink_shd_put()` locks the global mutex, obtains the `devlink_shd` from devlink private data, decrements the refcount, and destroys the shared instance when it reaches zero. Destruction removes the record from the global list, unregisters the devlink under its lock, frees the id, and frees the devlink.

`devlink_shd_get_priv()` returns the caller private area after the `devlink_shd` header.

## Dependencies
- Includes `<net/devlink.h>` and `devl_internal.h`.
- Uses `__devlink_alloc()`, `devlink_priv()`, `priv_to_devlink()`, `devl_register()`, `devl_unregister()`, and `devlink_free()`.
- Uses global list, mutex, refcount, `kstrdup()`, and `kfree()`.
- Uses `init_net` when allocating the shared devlink instance.

## Integration Points
- Drivers that have multiple physical or logical attachments to one shared device identity can call `devlink_shd_get()` with the same id.
- The returned devlink behaves like a normal registered devlink instance and can host other devlink objects registered by the driver.
- `devlink_shd_get_priv()` exposes driver-specific state associated with the shared instance.

## Risks
- All callers for a given id must pass identical ops, private size, and driver pointer; mismatches fail after a warning.
- `devlink_shd_create()` registers the devlink before adding it to `shd_list`; failure handling before list insertion is limited to allocation/id duplication failures.
- The global mutex serializes all shared-devlink get/put operations, which is simple but can become a contention point if used heavily.
- Callers must balance every successful get with put or the shared devlink will remain registered.

## Test/Build Signals
- Build signals include exported symbol resolution and access to internal allocation/register helpers.
- Unit or driver tests should cover first get creation, repeated get by same id, mismatch rejection, refcounted put without destruction until final reference, final unregister/free, and private data pointer stability.
