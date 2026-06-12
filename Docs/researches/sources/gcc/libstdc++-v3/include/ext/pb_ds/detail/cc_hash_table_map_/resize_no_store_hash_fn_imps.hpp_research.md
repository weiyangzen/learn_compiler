# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/resize_no_store_hash_fn_imps.hpp

## Purpose
- Implements entry relocation during resize when cached hash fragments are not available.

## Important APIs/Data Structures
- `resize_imp_no_exceptions_reassign_pointer(entry_pointer, entry_pointer_array, false_type)`.

## Control Flow
- For each entry, the helper recomputes the bucket from the current key, saves the old next pointer, prepends the entry into the new bucket chain, and returns the saved next pointer so the caller can continue walking the old chain.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- Because relocation rewrites `m_p_next` in place, the caller must always save the original next pointer before relinking the node.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
