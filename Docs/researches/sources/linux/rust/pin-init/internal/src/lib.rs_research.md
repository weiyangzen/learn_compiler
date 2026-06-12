# Research: sources/linux/rust/pin-init/internal/src/lib.rs

## Purpose
This is the proc-macro entry point for the `pin-init-internal` crate. It exports the actual macros re-exported by the public `pin-init` crate.

## Important APIs/Data Structures
Exported macros are `#[pin_data]`, `#[pinned_drop]`, derives `Zeroable` and `MaybeZeroable`, and function-like macros `init!` and `pin_init!`. Internal modules are `diagnostics`, `init`, `pin_data`, `pinned_drop`, and `zeroable`.

## Control Flow
Each entry parses proc-macro input with `syn::parse_macro_input!`, then invokes the relevant internal module inside `DiagCtxt::with`. `init!` and `pin_init!` share the same expander with different `pinned` booleans and default error type `::core::convert::Infallible`.

## Dependencies
It depends on `proc_macro::TokenStream`, `syn`, and the internal diagnostic and expansion modules. Feature cfgs control lint-reason support.

## Integration Points
The public crate re-exports these macros, so user code generally imports them from `pin_init`. The generated code references `::pin_init` runtime internals and public traits.

## Risks
This file is mostly dispatch, but all macro parsing failures occur at this boundary. Any mismatch between exported macro names and public re-exports breaks user-facing APIs. The default error type selected here affects macro syntax and type inference.

## Test/Build Signals
Building the public `pin-init` crate validates these proc macros are available. Doctests and examples exercise all six exported entry points.
