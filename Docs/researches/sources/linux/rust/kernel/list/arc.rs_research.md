# Research: sources/linux/rust/kernel/list/arc.rs

## Purpose
This file defines `ListArc`, a specialized `Arc` wrapper that owns exclusive permission to use a particular intrusive list link set. It is the ownership mechanism that makes the linked list in `list.rs` safe despite storing links inside shared refcounted objects.

## Important APIs/data structures
`ListArcSafe<ID>` tells a type how to update internal tracking when a `ListArc` is created or dropped. `TryNewListArc<ID>` allows fallible creation from an existing `Arc`. `impl_list_arc_safe!` generates tracking implementations using either `untracked` or `tracked_by` strategies. `ListArc<T, ID>` wraps `Arc<T>` transparently. `AtomicTracker<ID>` is a pinned atomic flag implementation of the tracking contract.

## Control flow
Construction from `UniqueArc` calls `on_create_list_arc_from_unique`, converts the unique reference into `Arc`, then transmutes the `Arc` into `ListArc`. `try_from_arc` delegates to `try_new_list_arc` and only transmutes if tracking moves from false to true. Dropping `ListArc` calls `on_drop_list_arc`. `into_arc` consumes the `ListArc` and explicitly updates tracking so normal `Arc` ownership remains.

## Dependencies
The file depends on `Arc`, `ArcBorrow`, `UniqueArc`, `AtomicFlag`, memory ordering primitives, allocator flags/errors, pin-init traits, and the crate `build_assert!` macro for distinct list IDs.

## Integration points
`List` consumes and returns `ListArc` values for insertions and removals. Types that embed list links must implement `ListArcSafe`, often through `impl_list_arc_safe!`. `AtomicTracker` enables creating a fresh list permission from shared `Arc` references when the object tracks the permission itself.

## Risks
The central risk is tracking drift: if tracking says no `ListArc` exists while one actually exists, two owners can mutate the same list links. The code permits the conservative opposite state, which can reject creation but remains memory safe. Raw conversions preserve tracking state and must be paired with the list code's insert/remove protocol.

## Test/build signals
Build validation comes from trait bounds and macro expansion rather than local tests. Important signals are successful compilation of `ListArc` coercions, pin-init construction paths, atomic acquire/release ordering support, and list doctests that exercise `ListArc::pin_init`.
