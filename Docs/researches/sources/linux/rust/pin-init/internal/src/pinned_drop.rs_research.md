# Research: sources/linux/rust/pin-init/internal/src/pinned_drop.rs

## Purpose
This file implements the `#[pinned_drop]` attribute, which turns a user-written safe-looking `PinnedDrop` impl into the exact unsafe trait implementation required by the runtime.

## Important APIs/Data Structures
The crate-visible API is `pinned_drop(args: Nothing, input: ItemImpl, dcx: &mut DiagCtxt) -> Result<TokenStream, ErrorGuaranteed>`.

## Control Flow
The macro rejects explicit `unsafe` from the user because the attribute supplies it. It requires a trait impl rather than an inherent impl, rejects negative impls, validates that the trait path ends in `pin_init::PinnedDrop`, rewrites the path to `::pin_init::PinnedDrop`, marks the impl unsafe, and appends an `OnlyCallFromDrop` parameter to any method named `drop`.

## Dependencies
It depends on `syn` for impl parsing and mutation, `quote`, and the diagnostic context. The generated signature depends on `::pin_init::__internal::OnlyCallFromDrop`.

## Integration Points
Structs using `#[pin_data(PinnedDrop)]` use this attribute on their `impl PinnedDrop`. The generated normal `Drop` from `pin_data.rs` creates the token and delegates to this method.

## Risks
Safety depends on the extra token preventing ordinary safe calls to `PinnedDrop::drop`. Path validation is strict and can reject unusual but equivalent imports. The macro only mutates a function named `drop`; malformed impls may be caught later by trait checking.

## Test/Build Signals
Compile-fail tests should cover inherent impls, unsafe user impls, negative impls, wrong trait paths, and missing `#[pin_data(PinnedDrop)]`. Positive tests should show drop delegation receives a pinned receiver.
