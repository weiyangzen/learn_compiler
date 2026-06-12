# Research: sources/linux/fs/btrfs/ulist.h

## Purpose

`ulist.h` declares Btrfs' unique-`u64` list helper. The structure combines fast uniqueness checks with simple iteration and is used by traversal code that must avoid revisiting nodes while still allowing new work to be appended during enumeration.

## Important APIs and Data Structures

- `struct ulist_iterator` holds `cur_list`, the linked-list cursor used by `ulist_next()`.
- `struct ulist_node` stores `val`, `aux`, a list node, and an rb-tree node.
- `struct ulist` stores `nnodes`, the list head, rb-root, and one preallocated node pointer.
- Lifecycle functions are `ulist_init()`, `ulist_release()`, `ulist_reinit()`, `ulist_alloc()`, `ulist_prealloc()`, and `ulist_free()`.
- Mutation functions are `ulist_add()`, `ulist_add_merge()`, `ulist_add_merge_ptr()`, and `ulist_del()`.
- Iteration uses `ULIST_ITER_INIT()` followed by repeated `ulist_next()` calls.

The pointer helper `ulist_add_merge_ptr()` stores a pointer in the `u64 aux` field and handles 32-bit builds with an intermediate `u64`.

## Control Flow

Callers create or initialize a `struct ulist`, then add unique values. Duplicate adds return without changing the stored aux. A caller initializes an iterator with `ULIST_ITER_INIT()` and repeatedly calls `ulist_next()` until it returns `NULL`. After use, callers release or free the ulist depending on whether the base object was embedded or dynamically allocated.

`ulist_add_merge_ptr()` forwards to `ulist_add_merge()` after converting pointer aux data to and from the integer representation.

## Dependencies

The header includes `<linux/types.h>`, `<linux/list.h>`, and `<linux/rbtree.h>`. It depends on kernel `gfp_t`, `u64`, `BITS_PER_LONG`, and `uintptr_t` semantics. The implementation uses kernel allocation and rb-tree/list helpers.

## Integration Points

- Traversal code includes this header when it needs a growable unique worklist keyed by logical addresses or object IDs.
- Callers can use integer aux values or pointer aux values through `ulist_add_merge_ptr()`.
- Locking is intentionally external, so the header can be used under whichever lock protects the caller's traversal state.

## Risks

- On 32-bit builds, pointer aux handling depends on correct `uintptr_t` conversion; misuse of `old_aux` pointers can corrupt the returned old pointer.
- The iteration contract is list-based rather than sorted; callers must not assume rb-tree order.
- Because locking is not embedded, concurrent users must consistently protect both mutation and iteration.
- The `aux` field is not updated on duplicate add, which can surprise code that expects merge-by-replacement.

## Test/Build Signals

- Build coverage should include 32-bit and 64-bit configurations to exercise both branches of `ulist_add_merge_ptr()`.
- API tests should cover embedded initialization, dynamic allocation, preallocation, pointer aux merging, and iteration macro use.
- Runtime misuse signals include missed traversal nodes, duplicate work due to not checking return codes, or stale aux data after duplicate insertion.
