# Research: sources/linux/include/linux/list_nulls.h

## Purpose
Defines hlist-like chains whose terminator is a tagged "nulls" marker rather than `NULL`. This lets lockless hash-table walkers detect which bucket or generation ended a traversal.

## Important APIs/Data Structures
`struct hlist_nulls_head` and `struct hlist_nulls_node` mirror hlist layout. `NULLS_MARKER(value)` encodes a marker in the low pointer bit. APIs include `INIT_HLIST_NULLS_HEAD`, `HLIST_NULLS_HEAD_INIT`, `is_a_nulls`, `get_nulls_value`, `hlist_nulls_unhashed`, `hlist_nulls_unhashed_lockless`, `hlist_nulls_empty`, `hlist_nulls_add_head`, `hlist_nulls_del`, and iteration macros.

## Control Flow
Initialization stores a tagged terminator. Insertion places a real node before the current first entry and preserves the marker at the end. Deletion relinks `pprev` to `next`; if `next` is a marker, no back pointer is updated. Iteration stops when `is_a_nulls(pos)` becomes true.

## Dependencies
Includes `poison` and `const` headers; relies on `READ_ONCE`, `WRITE_ONCE`, and pointer alignment that leaves the low bit available.

## Integration Points
Designed for hash tables that need lockless or RCU-like traversal and must distinguish an observed end marker from a concurrent movement to another bucket.

## Risks
Callers must not treat nulls markers as object pointers. Not all deletion helpers leave nodes in an unhashed state. Marker values should be chosen so lookup retry logic can detect bucket mismatch.

## Test/Build Signals
Compile-time users exercise marker-aware iteration. Runtime bugs often appear as container_of on tagged pointers, failed lookup retry logic, or poisoned `pprev` use after deletion.
