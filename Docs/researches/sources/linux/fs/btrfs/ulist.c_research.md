# Research: sources/linux/fs/btrfs/ulist.c

## Purpose

`ulist.c` implements a small Btrfs utility collection for unique `u64` values with an optional `u64` auxiliary value. It supports insertion, duplicate detection, deletion by value and aux, and enumeration where elements added during iteration are guaranteed to be visited later in that same iteration.

The data structure is intended for graph and tree traversal without recursion or duplicate visits, which matters in Btrfs because logical addresses are 64-bit and kernel stack depth is limited.

## Important APIs and Data Structures

- `ulist_init()` initializes an embedded or stack `struct ulist`.
- `ulist_release()` frees nodes and any preallocated node but leaves the base object owned by the caller.
- `ulist_reinit()` releases and reinitializes for reuse.
- `ulist_alloc()` and `ulist_free()` allocate and free a dynamic ulist.
- `ulist_prealloc()` stores one preallocated node in `ulist->prealloc` for a later allocation-sensitive insertion.
- `ulist_add()` inserts a unique value and aux.
- `ulist_add_merge()` inserts if absent and optionally returns the existing aux when the value is already present.
- `ulist_del()` removes an entry only when both value and aux match.
- `ulist_next()` iterates through the list-backed insertion order cursor.

Internally, `struct ulist` combines an rb-tree for fast lookup by `val`, a linked list for iteration, an `nnodes` count, and one preallocated `struct ulist_node`.

## Control Flow

Initialization sets the list head, rb-root, count, and prealloc pointer. Dynamic allocation wraps this with `kmalloc_obj()`.

Insertion first searches the rb-tree by value with `ulist_rbtree_search()`. If a node exists, insertion returns `0` and optionally exposes the existing aux. If absent, the code consumes `ulist->prealloc` or allocates a new node, fills `val` and `aux`, inserts into the rb-tree with `rb_find_add()`, links the node at the tail of the list, increments `nnodes`, and returns `1`.

Deletion searches by value, verifies the aux value matches, then calls `ulist_rbtree_erase()` to erase from both rb-tree and list, free the node, and decrement `nnodes`.

Iteration with `ulist_next()` advances `uiter->cur_list` through the linked list. Because insertions are appended to the tail, new elements added during iteration are reachable before the iterator reaches the list head again. Iteration order is not promised to be sorted.

Release walks the list safely, frees all nodes, frees the single preallocated node if present, and resets the rb-root and list head.

## Dependencies

The file includes `<linux/slab.h>`, `messages.h`, and `ulist.h`. It uses kernel rb-tree helpers `rb_find()`, `rb_find_add()`, and `rb_erase()`, kernel lists, Btrfs allocation wrappers such as `kmalloc_obj()` and `kzalloc_obj()`, `GFP` flags from callers, and `BUG_ON`/`ASSERT` diagnostics.

## Integration Points

- Btrfs graph and tree walkers can use ulist to avoid visiting the same logical address twice.
- Backreference and extent traversal code can use `aux` to store side-channel state associated with a logical address.
- Callers in allocation-sensitive paths can call `ulist_prealloc()` before taking locks or entering contexts where allocation failure handling is awkward.
- The caller owns locking; the implementation explicitly requires write locking for mutations and read locking for iteration when shared.

## Risks

- `ulist_next()` permits additions during iteration but not arbitrary deletion of the current or future nodes without external synchronization; callers must provide locking.
- `ulist_prealloc()` only stores one node. Callers needing many guaranteed insertions cannot rely on it for more than a single allocation.
- Duplicate insertion ignores the new aux value by design. Callers that need aux merging must use `old_aux` and handle the existing value explicitly.
- `ulist_del()` requires both value and aux to match; deleting by value alone will silently fail if aux differs.
- The comparator returns reversed signs relative to common numeric compare style because it is written for the rb helper's expectations; casual rewrites could invert tree ordering.

## Test/Build Signals

- Unit-style coverage should verify insertion return values for new and duplicate values, `old_aux` behavior, deletion with matching and nonmatching aux, and `nnodes` updates.
- Iteration tests should add nodes during enumeration and confirm newly appended nodes are visited.
- Allocation-failure tests should cover failed dynamic allocation and successful consumption of `prealloc`.
- Runtime diagnostics include `ASSERT(!ret)` after rb-tree insertion and `BUG_ON(ulist->nnodes == 0)` during erase.
- Build coverage should catch pointer/type drift between `ulist.c` and `ulist.h`.
