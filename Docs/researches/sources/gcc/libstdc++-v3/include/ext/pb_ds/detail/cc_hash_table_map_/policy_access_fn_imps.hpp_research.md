# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/policy_access_fn_imps.hpp

## Purpose
- Exposes the hash, equality, combining-hash, and resize policies stored as base classes on the table object.

## Important APIs/Data Structures
- `get_hash_fn`, `get_eq_fn`, `get_comb_hash_fn`, and `get_resize_policy`, each in const and non-const forms.

## Control Flow
- Every accessor returns the container viewed as the requested policy base, matching the policy-as-base design of the main table class.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- This style keeps accessors trivial but tightly couples public API shape to inheritance layout.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
