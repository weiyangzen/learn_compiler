# Research: sources/linux/rust/kernel/rbtree.rs

## Purpose

This file provides a safe Rust ownership wrapper around the kernel C red-black tree implementation from `include/linux/rbtree.h`. `RBTree<K, V>` owns all inserted nodes, maintains sorted lookup by `K: Ord`, and exposes allocation-aware insertion paths suitable for both normal sleepable contexts and preallocated no-allocation contexts.

## Important APIs and Data Structures

The primary types are `RBTree<K, V>`, `RBTreeNode<K, V>`, `RBTreeNodeReservation<K, V>`, `Entry`, `VacantEntry`, `OccupiedEntry`, `Cursor`, `CursorMut`, `Iter`, and `IterMut`. Internally, `Node<K, V>` embeds `bindings::rb_node` beside the key and value, and all C tree links point at that embedded field. `RBTreeNodeReservation` stores `KBox<MaybeUninit<Node<K, V>>>` so callers can allocate before entering non-sleepable sections.

## Control Flow

Insertion first walks the tree with `raw_entry`, comparing keys and tracking the parent plus child-link slot. Vacant insertions call `rb_link_node` followed by `rb_insert_color`; occupied insertions use `rb_replace_node` and return the old node. Lookups walk left or right until equality or null. Removal goes through `OccupiedEntry::remove_node` or cursor removal and calls `rb_erase` before converting the raw node back into a `KBox`. Iterators use `rb_first` and `rb_next`; `Drop` frees all nodes in postorder using `rb_first_postorder` and `rb_next_postorder`.

## Dependencies

The module depends on `bindings` for all C rbtree primitives, `container_of!` to recover `Node<K, V>` from `rb_node`, `KBox` and allocation `Flags` from the prelude/allocator layer, and core pointer primitives such as `NonNull`, `addr_of_mut`, and `MaybeUninit`.

## Integration Points

Callers can use `try_create_and_insert` for allocation plus insertion, or preallocate `RBTreeNode`/`RBTreeNodeReservation` for insertion under locks. The API integrates naturally with `for` loops via `IntoIterator` for shared and mutable tree references, and with map-style APIs through `entry`, `find_mut`, `get`, `remove`, and cursor lower-bound search.

## Risks

The main risk is preserving the invariant that every non-null C link points to the `links` field of a live `Node<K, V>`. Cursor removal and replacement must erase or replace before converting raw pointers back to ownership. The API is not internally synchronized, so concurrent mutation requires external locking. The `K: Ord` ordering must be stable while nodes remain in the tree.

## Test and Build Signals

The file has extensive doctest examples covering insertion, replacement, iteration, preallocation, cursor movement, lower-bound lookup, value mutation, and removal. Build-time signal comes from type checking unsafe pointer conversions against the generated `bindings` C API and from any kernel Rust doctest/KUnit configuration that exercises the examples.
