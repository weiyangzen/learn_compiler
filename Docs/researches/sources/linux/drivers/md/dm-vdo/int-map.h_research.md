# Research: sources/linux/drivers/md/dm-vdo/int-map.h

## Purpose
`int-map.h` declares the opaque VDO integer-to-pointer map API. It documents the map contract without exposing the hopscotch hash table internals implemented in `int-map.c`.

## Important APIs and Data Structures
- `struct int_map` is forward-declared and opaque to users.
- `vdo_int_map_create()` allocates a map sized for an expected entry count, with zero selecting a default.
- `vdo_int_map_free()` releases only the map storage, not stored values.
- `vdo_int_map_size()`, `vdo_int_map_get()`, `vdo_int_map_put()`, and `vdo_int_map_remove()` provide the basic map operations.
- `vdo_int_map_put()` accepts an `update` flag and can return the old value through `old_value_ptr`.

## Control Flow
- Callers create a map, perform external synchronization if concurrent access is possible, and free the map after removing or separately owning stored values.
- Insertions with an existing key either replace or retain the old pointer depending on `update`; insertions with absent keys always add the new pointer.
- Removals return the previous value so callers can release or continue owning it.

## Dependencies
- Depends on kernel compiler attributes and integer types.
- Return values use VDO/UDS status conventions from the implementation side.

## Integration Points
- The header is included by logical zone, physical zone, and I/O submitter modules for in-flight operation maps.
- The opaque type allows the implementation to change hashing strategy without callers changing field accesses.

## Risks
- The API explicitly does not support `NULL` values; callers relying on `NULL` as a legitimate payload will get `-EINVAL` on put.
- The header does not state locking rules beyond the implementation documentation; users must know it is not internally synchronized.

## Test/Build Signals
- Compile checks should ensure all users include required kernel type definitions before calling the API.
- Unit tests or kernel self-tests should validate value ownership behavior and update semantics.
