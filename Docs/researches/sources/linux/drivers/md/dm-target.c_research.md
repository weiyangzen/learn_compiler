# Research: sources/linux/drivers/md/dm-target.c

## Purpose
`dm-target.c` maintains the global registry of device-mapper target types and implements the built-in `error` target. The registry supports target lookup with module autoloading, registration/unregistration by modules, iteration over registered target types, and module reference management.

## Important APIs/Data Structures
- Global `_targets` list stores registered `struct target_type` objects under `_lock`.
- `dm_get_target_type()` looks up a target by name, requests module `dm-<name>` if missing, and takes a module reference.
- `dm_put_target_type()` releases the module reference.
- `dm_register_target()` and `dm_unregister_target()` add/remove target types and are exported to target modules.
- `struct io_err_c` stores optional backing device and start sector for the `error` target when it is configured with a device range.
- `error_target` is the built-in target type named `"error"`.

## Control Flow
Target lookup first searches under the registry read lock and tries to acquire the target module. If no target is found, `request_module("dm-%s", name)` is called and lookup is retried. Registration takes the write lock, rejects duplicate names, and adds the target to the list. Unregistration verifies the target exists, deletes it, and treats unknown unregistration as a critical bug.

The `error` target constructor optionally parses a backing `<dev> <sector>` pair, opens the device to inherit limits/zoned information, and marks discards as supported with one discard bio so discards return I/O errors rather than unsupported. Its map and request map callbacks always return `DM_MAPIO_KILL`. Optional zoned support reports zones through the backing device. Iterate-devices exposes the optional backing range, I/O hints advertise discard capability, and DAX direct access returns `-EIO`.

`dm_target_init()` registers the built-in error target; `dm_target_exit()` unregisters it.

## Dependencies
The file depends on `dm-core.h`, kernel module loading/reference APIs, block bio/request types, DAX types, and optional zoned block APIs. It relies on table/device helpers from `dm-table.c` for opening backing devices and querying table mode.

## Integration Points
- `dm-table.c` calls `dm_get_target_type()` during table load and `dm_put_target_type()` during destruction.
- Target modules call exported register/unregister functions.
- The `error` target can fill holes in logical volumes or represent failed areas while still contributing underlying-device limits when configured with a device.
- Zone reporting integrates with DM zoned paths when `CONFIG_BLK_DEV_ZONED` is enabled.

## Risks
- Module reference handling must match every successful target lookup or target modules can unload while in use.
- Duplicate registration is rejected, but target name string lifetime remains the module's responsibility.
- `dm_unregister_target()` BUGs on unknown targets, so module exit ordering must be correct.
- The `error` target has two modes: wildcard without backing device and backed range. Queue-limit and zoned behavior differ between them.
- Always killing I/O is intentional; tests must not mistake successful table load for successful I/O.

## Test/Build Signals
- Build validates exported registry APIs and optional zoned/DAX hooks.
- Registry tests should cover duplicate registration, lookup autoload, module ref put, and unregister.
- `error` target tests should verify table load with zero or two args, all mapped I/O failing, discard returning an I/O error, status behavior through table output elsewhere, and backed-device iterate/zoned reporting.
