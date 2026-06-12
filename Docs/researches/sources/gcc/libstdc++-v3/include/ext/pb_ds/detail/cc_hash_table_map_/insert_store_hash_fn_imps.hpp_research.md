# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/insert_store_hash_fn_imps.hpp

## Purpose
- Implements insertion for the stored-hash table variant.

## Important APIs/Data Structures
- `insert_imp(const_reference, true_type)`.
- Uses a combined position or hash pair from `ranged_hash_fn_base` and equality checks that compare cached hash fragments before full key equality.

## Control Flow
- The function computes the bucket and secondary hash value once, scans for duplicates, and either returns the existing iterator or inserts a new entry whose cached hash is initialized by `insert_new_imp`.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- Cached-hash correctness is now part of insertion, so any inconsistency between the computed hash fragment and the stored value poisons later lookup and erase.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
