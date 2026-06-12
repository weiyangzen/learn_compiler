# Research: sources/linux/rust/proc-macro2/marker.rs

## Purpose
This file centralizes the marker field used by public `proc-macro2` wrapper types to control auto-trait behavior.

## Important APIs/data structures
`ProcMacroAutoTraits` is a crate-private zero-sized struct wrapping `PhantomData<Rc<()>>`. The public wrappers store this marker to inherit the desired `!Send`/`!Sync` behavior associated with `Rc`, while the file explicitly implements `UnwindSafe` and `RefUnwindSafe`. `MARKER` is the reusable constant value.

## Control flow
There is no dynamic control flow. Type-level behavior is determined by the marker's fields and trait impls. Under semver-exempt fallback or super-unstable configurations the marker can derive `PartialEq` and `Eq`.

## Dependencies
The file uses `alloc::rc::Rc`, `core::marker::PhantomData`, and unwind-safety traits from `core::panic`.

## Integration points
`lib.rs` imports `ProcMacroAutoTraits` and `MARKER` and stores the marker in `TokenStream`, `LexError`, `Span`, `Ident`, `Literal`, and iterator wrappers. This keeps public type auto-traits aligned with compiler proc-macro limitations even when the fallback representation might otherwise be thread-safe.

## Risks
Changing this marker changes cross-thread and unwind trait behavior for the public API, which can be a semver-visible break. The explicit unwind-safety impls are deliberate and should not be removed without checking downstream assumptions.

## Test/build signals
There are no direct tests. Build failures or trait-bound changes in dependent crates would be the main signal if marker behavior regressed.
