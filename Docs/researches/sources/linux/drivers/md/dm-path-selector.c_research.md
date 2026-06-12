# Research: sources/linux/drivers/md/dm-path-selector.c

## Purpose
`dm-path-selector.c` implements the registry for Device Mapper multipath path selector types. Selectors provide pluggable algorithms for choosing the next usable path within a priority group.

## Important APIs/Data Structures
`struct ps_internal` wraps a copied `struct path_selector_type` with a list node. `_path_selectors` is the global registry list, protected by `_ps_lock`. Public APIs are `dm_register_path_selector()`, `dm_unregister_path_selector()`, `dm_get_path_selector()`, and `dm_put_path_selector()`.

## Control Flow
Registration copies the provided selector type, takes the write semaphore, rejects duplicate names, and links the selector. Lookup takes the read semaphore and pins the owning module with `try_module_get()`. If lookup fails, `dm_get_path_selector()` requests module `dm-<name>` and retries. `dm_put_path_selector()` releases the module reference after finding the registered type. Unregistration removes the wrapper under the write semaphore and frees it.

## Dependencies
The registry depends on kernel modules, semaphore locking, list APIs, slab allocation, Device Mapper logging/types, and `dm-path-selector.h` for selector contracts.

## Integration Points
`dm-mpath.c` calls `dm_get_path_selector()` while parsing a multipath table and `dm_put_path_selector()` when destroying priority groups. Individual selector modules call the register/unregister exports from module init/exit.

## Risks
The registry copies the selector structure, so the caller must keep callback code valid through module reference counting rather than relying on the original structure address. Duplicate names return `-EBUSY`. `dm_put_path_selector()` searches by name, so corrupted or transient selector names would break module reference release.

## Test/Build Signals
Build should export the register/unregister symbols for selector modules. Runtime signals include autoloading `dm-<selector>`, duplicate registration rejection, successful module reference pinning during active multipath use, and clean unregistration when selector modules unload.
