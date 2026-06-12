# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/erase_no_store_hash_fn_imps.hpp

## Purpose
- Implements key-based erase when entries do not store cached hash values.

## Important APIs/Data Structures
- `erase(key_const_reference)` and `erase_in_pos_imp(key_const_reference, size_type)`.
- Uses `ranged_hash_fn_base` to choose the bucket and `hash_eq_fn_base` to test keys while notifying erase-search events to the resize policy.

## Control Flow
- The erase path scans the target bucket chain, handles head-node and interior-node removal separately, updates the used-entry count, and performs best-effort shrinking afterwards.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- Every equality comparison recomputes only the bucket position and then linearly scans the chain, so bad hash distribution or equality bugs directly hurt correctness and complexity.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
