# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/cmp_fn_imps.hpp

## Purpose
- Implements full-container equality and inequality comparisons for collision-chaining hash tables.

## Important APIs/Data Structures
- `operator==`, `cmp_with_other`, and `operator!=`.
- Comparison uses `find_key_pointer` to locate each key from the other container and conditionally compares mapped values in map mode.

## Control Flow
- The algorithm first compares sizes, then iterates the other container and probes this container for each key, returning false on any missing key or mismatched mapped value.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- This comparison is O(n) average but probe-heavy, so hash-quality regressions or poor equality functions make it unexpectedly expensive.
- The semantics depend on the map-versus-set compile-time indicator because mapped-value comparison is only compiled in map mode.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
