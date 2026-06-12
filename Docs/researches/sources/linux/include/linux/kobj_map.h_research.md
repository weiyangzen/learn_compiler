# Research: sources/linux/include/linux/kobj_map.h

## Purpose
This header declares the device-number to kobject mapping API used by subsystems that need to resolve `dev_t` ranges to owning kernel objects.

## Important APIs/Data Structures
`kobj_probe_t` is a callback type returning a `struct kobject *` for a `dev_t`. `struct kobj_map` is opaque. APIs include `kobj_map()`, `kobj_unmap()`, `kobj_lookup()`, and `kobj_map_init()`.

## Control Flow
A subsystem initializes a map with a probe callback and mutex, maps device-number ranges to modules/probe data, and later looks up a `dev_t` to obtain the matching kobject and index. Unmap removes a registered range.

## Dependencies
It depends on mutex definitions, `dev_t`, `struct module`, and kobject declarations supplied by consumers or included headers.

## Integration Points
The map supports character/block-device style lookup flows where open paths translate major/minor numbers into live device kobjects.

## Risks
Range registration and unregistration must be synchronized with object/module lifetime. Probe callbacks must handle partial matches and index output correctly.

## Test/Build Signals
Tests should cover overlapping ranges, lookup misses, module lifetime retention, unmap behavior, and concurrent lookup/update under the supplied mutex.
