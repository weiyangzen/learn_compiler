# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/erase_store_hash_fn_imps.hpp

## Purpose
- Implements key-based erase for the stored-hash variant of the collision-chaining table.

## Important APIs/Data Structures
- `erase_in_pos_imp(key_const_reference, const comp_hash&)`.
- Combines bucket selection with cached-hash equality fast paths from `hash_eq_fn_base`.

## Control Flow
- The function scans the chosen bucket, compares both keys and cached hash fragments, removes the matching node if found, updates counts, and performs no-throw shrink checks.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- A stale `m_hash` can make an existing key unreachable to erase even if the key object itself is still correct.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
