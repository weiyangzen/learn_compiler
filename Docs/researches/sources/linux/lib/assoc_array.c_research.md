# Research: sources/linux/lib/assoc_array.c

## Purpose
`assoc_array.c` implements the Linux generic associative array: an RCU-readable, radix-like tree keyed through caller-provided operations. It supports lookup, full iteration, scripted insert/delete/clear operations, destructive destroy, and garbage collection that rebuilds a compacted tree.

## Important APIs and Data Structures
- Public APIs: `assoc_array_iterate()`, `assoc_array_find()`, `assoc_array_destroy()`, `assoc_array_insert()`, `assoc_array_insert_set_object()`, `assoc_array_delete()`, `assoc_array_clear()`, `assoc_array_apply_edit()`, `assoc_array_cancel_edit()`, and `assoc_array_gc()`.
- Caller contract: `struct assoc_array_ops` supplies key chunk extraction, object comparison, object difference, and object freeing.
- Internal metadata: `struct assoc_array_node`, `struct assoc_array_shortcut`, pointer tag helpers, `struct assoc_array_edit`, and `struct assoc_array_walk_result`.
- The tree stores leaves as tagged object pointers and metadata as nodes or shortcuts.

## Control Flow
Read paths call `assoc_array_walk()` to descend through nodes and shortcuts using key chunks. `assoc_array_find()` then scans the terminal node for a matching leaf. `assoc_array_iterate()` performs a two-pass node traversal: leaves first, metadata second, preserving progress across concurrent replacements.

Write paths allocate an edit script before mutating the tree. Insertion handles empty trees, replacement/free slots in terminal nodes, node splits, all-leaf clustering with shortcut creation, and mid-shortcut splits. Deletion clears a matching leaf and may collapse small subtrees into one node. `assoc_array_apply_edit()` publishes leaf/backpointer/slot changes with write barriers and schedules old metadata/objects for RCU cleanup.

Garbage collection copies retained leaves into a new tree, folds small child nodes upward, removes redundant shortcuts, then swaps the root through the same edit cleanup path.

## Dependencies
The file depends on RCU primitives, slab allocation, error pointers, and `linux/assoc_array_priv.h` for tagged pointer layout and constants. It uses `BUG_ON()`, `READ_ONCE()`, `smp_wmb()`, and `call_rcu()` for invariants and publication.

## Integration Points
Associative-array users provide locking around mutations and RCU read-side protection around lookups/iteration. The API is integrated with keyrings and other kernel subsystems that need compact key-indexed object storage with concurrent readers.

## Risks
- Pointer tagging assumes alignment guarantees for leaves and metadata.
- Concurrent iteration may visit objects more than once during modification; callers must lock if exactly-once iteration matters.
- Edit scripts require the caller to hold mutation exclusion until `assoc_array_apply_edit()` or `assoc_array_cancel_edit()`.
- RCU cleanup defers freeing removed leaves, so object lifetime and `free_object()` behavior must match RCU rules.
- The implementation is branch-heavy and invariant-sensitive; shortcut splitting/collapse bugs can corrupt backpointers or counts.

## Test/Build Signals
- Build coverage requires `linux/assoc_array_priv.h` and all pointer-tag helpers to match this implementation.
- Functional tests should cover empty insertion, replacement, node splitting, shortcut splitting, deletion collapse, clear, destroy, GC retention/drop, and RCU read concurrency.
- Debug builds with `CONFIG_DEBUG_OBJECTS_RCU_HEAD`, lockdep, and `BUG_ON()` paths help catch malformed edit scripts and broken tree invariants.
