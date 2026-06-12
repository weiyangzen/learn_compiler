# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/cc_hash_table_map_/cc_ht_map_.hpp

## Purpose
- Defines the collision-chaining hash-table implementation class used for both map and set flavors of pb_ds hash containers.

## Important APIs/Data Structures
- Public APIs cover construction, insertion, subscript access for maps, lookup, erasure, iteration, policy access, and optional debug or trace hooks.
- Important data structures are the bucket array `m_entries`, per-bucket singly linked `entry` nodes, live counters `m_num_e` and `m_num_used_e`, and the policy bases for hash, equality, range hashing, and resizing.

## Control Flow
- Most public APIs dispatch through a template indicator that selects stored-hash or non-stored-hash behavior, while common inline helpers in this header implement key insertion, lookup, iterator advancement, and debug entry-point plumbing.
- Search paths notify the resize policy about search start, collision, and end events, which lets resizing heuristics observe actual hash-table behavior.

## Dependencies
- Depends on `ranged_hash_fn`, `hash_eq_fn`, `types_traits`, allocator rebinding, optional `debug_map_base`, and a resize policy supplied as a template parameter.
- Bucket traversal and iterator state are shared through the local `entry` linked-list node type and `m_entries` bucket array.

## Integration Points
- These headers implement pb_ds collision-chaining hash maps and sets, with map-versus-set and stored-hash-versus-nonstored-hash differences selected by template indicators.
- Insert, find, erase, resize, and iterator helpers are tightly coupled through search notifications on the resize policy and equality/hash callbacks from the policy bases.

## Risks
- This header is the coordination hub for many policies and specializations, so a small signature or data-layout change can break insert, find, resize, and iterators simultaneously.
- Stored-hash mode adds another source of truth, making stale cached hashes a real correctness hazard if any mutation path forgets to refresh them.

## Test/Build Signals
- Successful inclusion into pb_ds hash-table instantiations is the main build signal because the implementation is header-only.
- Debug-mode checks validate bucket accounting, key existence tracking, and optional stored-hash consistency; resize-policy notifications are also observable integration signals.
