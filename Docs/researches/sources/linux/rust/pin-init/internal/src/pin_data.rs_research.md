# Research: sources/linux/rust/pin-init/internal/src/pin_data.rs

## Purpose
This file implements `#[pin_data]`, which records which struct fields are structurally pinned, generates projection APIs, controls `Unpin`, and optionally wires pinned destruction.

## Important APIs/Data Structures
`Args` parses either no argument or `PinnedDrop`. `pin_data(args, input, dcx)` transforms struct items. Generated artifacts include a projection struct, `project` method, `__ThePinData`, `HasPinData` and `PinData` impls, an `Unpin` analysis helper, and drop-related guard traits or a `Drop` impl.

## Control Flow
The macro accepts only structs. It rewrites `Self` in generics and fields to the concrete type, strips `#[pin]` markers while recording pinned fields, warns when `PhantomPinned` lacks `#[pin]`, generates conditional `Unpin` based only on pinned fields, generates projection fields as `Pin<&mut T>` for pinned fields and `&mut T` otherwise, and generates initializer projection functions that require `PinInit` for pinned fields and `Init` for unpinned fields.

## Dependencies
It depends on `syn`, `quote`, `DiagCtxt`, and public/runtime pin-init traits such as `HasPinData`, `PinData`, `Init`, `PinInit`, and `PinnedDrop`.

## Integration Points
`init.rs` relies on generated `__pin_data()` and field initializer methods. User code relies on generated `project` for safe pin projection. `pinned_drop.rs` relies on `PinnedDrop` being specified here when custom pinned destruction is needed.

## Risks
The implementation assumes named fields; tuple structs would hit `expect`. Safety depends on generated projection methods matching structural pinning exactly. The conflict-trait trick preventing normal `Drop` or forgotten `PinnedDrop` argument must stay aligned with Rust coherence behavior. Rewriting `Self` must not descend into nested items.

## Test/Build Signals
Compile tests should cover pinned and unpinned fields, generic structs with `Self` bounds, `PhantomPinned` diagnostics, custom `PinnedDrop`, forbidden normal `Drop`, and projection types.
