# Research: sources/linux/rust/kernel/interop/list.rs

## Purpose
This file provides typed, read-only Rust iteration over C intrusive doubly circular linked lists based on `struct list_head`. It is intended for FFI cases where C owns or exposes list nodes.

## Important APIs and Data Structures
- `pub struct CListHead` is a pinned transparent wrapper around `bindings::list_head`.
- `CListHead::from_raw`, `as_raw`, `next`, `is_linked`, and `new` expose sentinel/node operations.
- `struct CListHeadIter` iterates raw list-head nodes until it reaches the sentinel.
- `pub struct CList<T, const OFFSET: usize>` represents a typed sentinel list of items containing a `list_head` at `OFFSET`.
- `pub struct CListIter<'a, T, OFFSET>` yields `&T` by subtracting the field offset from each node pointer.
- `clist_create!` validates the field type, computes `offset_of!`, and constructs a typed `CList`.

## Control Flow
A sentinel `CListHead` starts iteration at `head.next()`. Each iterator step returns the current node unless it equals the sentinel, then advances through `next`. Typed iteration converts each returned `list_head` pointer into its containing item via `byte_sub(OFFSET)`. New list heads are pin-initialized by calling `INIT_LIST_HEAD`.

## Dependencies
The file depends on `bindings::list_head`, `bindings::INIT_LIST_HEAD`, `Opaque`, `pin_init`, `PhantomData`, and `FusedIterator`. The macro uses `core::mem::offset_of!` and compile-time field type checking.

## Integration Points
The GPU buddy allocator uses `CListHead` to own the allocation list and `clist_create!` to iterate C `gpu_buddy_block` nodes. Other C interop wrappers can use the same pattern when a C subsystem returns a sentinel list.

## Risks
Safety depends on callers guaranteeing initialized non-null links, stable lifetime, no concurrent mutation, correct offset, and compatible transparent item layout. `is_linked` treats a self-pointing sentinel as empty/unlinked; users must understand this list-head convention. The `Sync` implementation assumes no mutation through shared references.

## Test/Build Signals
The documentation example builds a sample C-style list and iterates typed items. Build-time field checking in `clist_create!` is a strong signal against selecting a non-`list_head` field.
