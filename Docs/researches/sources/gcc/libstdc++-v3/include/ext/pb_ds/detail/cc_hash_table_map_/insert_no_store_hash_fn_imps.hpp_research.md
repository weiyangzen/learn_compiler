# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/insert_no_store_hash_fn_imps.hpp

## Purpose
- Implements key insertion when entries do not cache hash metadata.

## Important APIs/Data Structures
- `insert_imp(const_reference, false_type)`.
- Uses `ranged_hash_fn_base` for bucket selection and `hash_eq_fn_base` to reject duplicates.

## Control Flow
- The function probes the bucket chain, notifies the resize policy about collisions, returns an iterator to the existing value on duplicate, or delegates to `insert_new_imp` to allocate and link a new entry.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- Duplicate detection is linear in chain length, so poor hash distribution can make insertion unexpectedly expensive even without resizing.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
