# Research: sources/linux/rust/kernel/list.rs

## Purpose
This file implements an intrusive linked list for Rust kernel objects. It lets a `List<T, ID>` own `ListArc<T, ID>` references while using prev/next links embedded inside each object, preserving exclusive permission to mutate those links.

## Important APIs/data structures
`List<T, ID>` stores a pointer to the first `ListLinksFields` in a circular doubly-linked list. `ListItem<ID>` is the unsafe trait connecting an object to its embedded `ListLinks<ID>`. `ListLinks` stores opaque prev/next fields, while `ListLinksSelfPtr<T>` additionally stores a pointer to the full object for trait-object support. `Iter`, `IntoIter`, `Cursor`, and `CursorPeek` provide traversal and mutation APIs.

## Control flow
Insertion consumes a `ListArc`, converts it into a raw pointer, calls `T::prepare_to_insert`, and splices the node into the circular list. Removal unlinks the node, nulls its links, calls `T::post_remove`, and reconstructs the `ListArc`. `push_all_back` splices two circular lists together. Cursors maintain a pointer to the next element and use `peek_next` or `peek_prev` to inspect or remove adjacent nodes.

## Dependencies
The implementation depends on `ListArc` from `list/arc.rs`, list trait macros from `impl_list_item_mod.rs`, `ListArcField` helpers from `arc_field.rs`, `ArcBorrow`, `Opaque`, pin-init, and `container_of!` from `lib.rs`.

## Integration points
Kernel subsystems can embed `ListLinks` into refcounted objects, declare list support with the exported macros, then use `List` as an owning container. The `ID` const generic allows multiple independent link fields and list memberships on the same object type.

## Risks
Safety relies on strict alternation of `prepare_to_insert` and `post_remove`, correct `ListItem` implementations, and not calling unsafe `remove` for an item in a different list with the same `ID`. Pointer provenance is handled carefully, but manual trait implementations can violate the list invariants.

## Test/build signals
The file has extensive doctest examples for basic operations, trait-object lists, cursor removal, insertion, and merge patterns. Build signals include macro expansion for list trait declarations, pin-init support for link fields, and trait bounds proving `ListArc<T, ID>` send/sync behavior.
