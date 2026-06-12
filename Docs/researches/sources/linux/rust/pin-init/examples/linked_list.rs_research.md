# Research: sources/linux/rust/pin-init/examples/linked_list.rs

## Purpose
This example implements an intrusive circular doubly linked list node whose address must remain stable. It demonstrates `#[pin_data(PinnedDrop)]`, self-referential initialization, and cleanup through pinned drop.

## Important APIs/Data Structures
`ListHead` contains `next`, `prev`, and a pinned `PhantomPinned`. `Link` wraps `Cell<NonNull<ListHead>>`. Constructors `new`, `insert_next`, and `insert_prev` return `impl PinInit<Self>`. `PinnedDrop` unlinks a node from the list on drop.

## Control Flow
Constructors use `pin_init!(&this in ...)` to obtain the final slot address before initialization. A standalone node points both links at itself. Insert constructors update neighboring links while initializing the new node. `drop` checks whether the node is linked to another node and patches neighboring links to bypass it. The example `main` creates heap and stack-pinned nodes, prints them, and walks the list.

## Dependencies
It depends on `core::cell::Cell`, `NonNull`, `Pin`, `PhantomPinned`, `pin_init::*`, and the local `error` module for fallible heap allocation.

## Integration Points
`mutex.rs` reuses `ListHead` as a wait-list primitive. The example shows how pin-init supports intrusive data structures whose internal pointers depend on final addresses.

## Risks
Safety depends on the raw `Link` pointers always forming a consistent circular list. `Cell` permits mutation through shared references, so logical invariants are outside Rust's borrow checker. Bad pointer updates or dropping while externally referenced would be unsound.

## Test/Build Signals
With `std` or `alloc`, `main` is also marked as a test under `cfg_attr(test, test)`. Successful execution validates insertion, traversal, and drop-time unlinking for mixed heap and stack-pinned nodes.
