# Research: sources/linux/lib/generic-radix-tree.c

## Purpose

This file implements the out-of-line operations for the generic radix tree helper. It provides byte-offset lookup, allocating lookup, forward and reverse iterators, preallocation, and whole-tree free for sparse arrays backed by fixed-size radix nodes.

## Important APIs/Data Structures

- `struct __genradix` stores the tagged root pointer.
- `struct genradix_root` encodes both root node pointer and depth in low bits.
- `struct genradix_node` holds child pointers at interior levels and data bytes at leaves.
- `__genradix_ptr()` returns an existing pointer for an offset.
- `__genradix_ptr_alloc()` grows depth and allocates missing nodes as needed, optionally consuming a caller-preallocated node.
- `__genradix_iter_peek()` and `__genradix_iter_peek_prev()` skip unallocated regions during forward and reverse iteration.
- `__genradix_prealloc()` ensures storage exists up to a byte size, and `__genradix_free()` releases all nodes.

## Control Flow

Allocating lookup reads the root, grows the tree until the requested offset fits, and uses `cmpxchg_release()` to publish new roots or child nodes safely under concurrent access. It then descends level by level using offset bits, allocates missing children, and returns a pointer into the leaf data. Iterators read the root, validate the offset against the current depth, descend toward the target, and when encountering a missing child advance or retreat to the next possible allocated subtree. Free swaps the root to NULL and recursively frees the old tree.

## Dependencies

- Depends on `<linux/generic-radix-tree.h>` for layout, inline lookup, node allocation/free helpers, and constants such as `GENRADIX_ARY`, `GENRADIX_NODE_SIZE`, and shifts.
- Uses atomic root/child publication via `READ_ONCE()`, `cmpxchg_release()`, and `xchg()`.
- Uses GFP allocation flags and kmemleak-related declarations through included headers.

## Integration Points

- Generic radix tree macros in the public header wrap these byte-oriented helpers for typed sparse arrays.
- Callers that want allocation outside a locked path can pass a preallocated node pointer to `__genradix_ptr_alloc()`.
- Iteration helpers drive higher-level typed iterator macros that skip unallocated pages.

## Risks

- `__genradix_free()` unconditionally calls the recursive free helper on the old root-derived node; callers must only free initialized trees and must coordinate with concurrent readers/writers.
- Offset arithmetic has overflow handling in iterators, but callers still need to avoid object-size calculations that wrap before reaching these helpers.
- Allocation can fail mid-growth and return NULL with the tree partially grown, which is expected but may surprise code assuming all-or-nothing preallocation.
- Correct behavior relies on the tagged root encoding matching the alignment of allocated nodes.

## Test/Build Signals

- Build coverage comes from users of the generic radix tree header and exported symbols.
- Runtime signals include NULL for unallocated or allocation-failed lookups, iterator termination at `SIZE_MAX`/NULL, and successful full preallocation returning zero.
- There is no in-file self-test; typed sparse-array users are the practical validation path.
