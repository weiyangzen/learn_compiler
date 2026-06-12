# Research: sources/linux/drivers/base/map.c

## Purpose
`map.c` implements the `kobj_map` lookup structure that maps `dev_t` ranges to probe callbacks capable of returning the owning `kobject`. It is part of the generic device-number to object resolution infrastructure.

## Important APIs/Data Structures
`struct kobj_map` contains 255 hash buckets of `struct probe` chains plus an external mutex pointer. Exported APIs are `kobj_map()`, `kobj_unmap()`, `kobj_lookup()`, and `kobj_map_init()`. Each probe record stores the covered `dev_t` range, owner module, callback, optional lock function, and opaque data.

## Control Flow
`kobj_map_init()` allocates the map and installs a base probe that spans the full device-number space. `kobj_map()` allocates one probe record per major bucket touched by the requested range and inserts them ordered by ascending range size so narrower mappings win first. `kobj_lookup()` hashes by major, scans candidate probes that cover the target `dev_t`, grabs the module reference, optionally calls the per-probe lock, drops the global mutex, and invokes the callback. If the callback returns NULL, lookup retries because the mapping may have changed concurrently. `kobj_unmap()` removes the matching records for a range and frees the first removed allocation block.

## Dependencies
The file depends on `<linux/kobj_map.h>`, module reference counting, device-number helpers from `<linux/kdev_t.h>`, allocation helpers, and a caller-supplied mutex that serializes the domain.

## Integration Points
Character and block device infrastructure can use this map to resolve `dev_t` values into concrete device kobjects or backing objects. The caller owns the mutex and supplies probe/lock callbacks tailored to its subsystem.

## Risks
The file comments already note scalability concerns for large `dev_t` spaces. The unusual allocation pattern in `kobj_map()` and freeing only the first removed block in `kobj_unmap()` relies on all per-major probe records for one mapping living in one contiguous allocation. Callback retries after dropping the mutex are necessary for correctness but complicate reasoning about concurrent updates.

## Test/Build Signals
Functional validation means registering overlapping ranges, ensuring narrower ranges win, and confirming module references and optional locks are honored during lookup. The built-in comment warning about data-structure scalability is also a design signal for performance-sensitive users.
