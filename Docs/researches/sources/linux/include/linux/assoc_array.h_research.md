# Research: sources/linux/include/linux/assoc_array.h

## Purpose
This header declares the public API for the kernel generic associative array implementation, a trie-like indexed object store enabled by `CONFIG_ASSOCIATIVE_ARRAY`.

## Important APIs and Data Structures
`struct assoc_array` stores a tagged root pointer and leaf count. `struct assoc_array_ops` supplies object/key operations: key chunk extraction, object key chunk extraction, object comparison, difference calculation, and object freeing. Public operations include initialization, iteration, find, destroy, insert, replacing the object in an insert edit, delete, clear, applying/canceling edits, and garbage collection. `struct assoc_array_edit` is an opaque edit transaction handle.

## Control Flow
Callers initialize an array, describe key behavior through `assoc_array_ops`, and perform insert/delete/clear operations that return an edit object. The edit is applied to commit preallocated changes or canceled to abandon them. GC iterates objects with a predicate and can remove rejected objects.

## Dependencies
The declarations are compiled only under `CONFIG_ASSOCIATIVE_ARRAY` and include `linux/types.h`. Private implementation details live in `assoc_array_priv.h`.

## Integration Points
Associative arrays are used by kernel subsystems that need indexed lookup with custom key extraction and RCU-friendly edits. The edit/apply model integrates with callers that need allocation before publishing changes.

## Risks
The operation callbacks define key semantics; inconsistent `get_key_chunk()`, `compare_object()`, and `diff_objects()` can corrupt lookup behavior. Callers must apply or cancel edit handles exactly once. The public header disappears under disabled config, so users must be Kconfig-gated.

## Test and Build Signals
Build signals require `CONFIG_ASSOCIATIVE_ARRAY`. Runtime tests should cover insert/find/delete/clear, duplicate keys, iteration ordering expectations, GC removal, edit cancellation, and object-free callback invocation.
