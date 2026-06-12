# Research: sources/linux/rust/macros/export.rs

## Purpose
This file implements the helper behind the `#[export]` macro. Its job is to expose a Rust function to C by disabling Rust name mangling and compile-checking the Rust signature against the bindgen declaration.

## Important APIs/Data Structures
The single crate-visible API is `export(f: syn::ItemFn) -> TokenStream`. It consumes a parsed function item and re-emits it with `#[no_mangle]` plus a generated const type check.

## Control Flow
Expansion extracts the function identifier, emits a `const _: ()` block with an `if true { ::kernel::bindings::name } else { name }` expression, and then emits the function under `#[no_mangle]`. Rust type checking requires both branches to have the same type, which catches mismatches with the C header declaration.

## Dependencies
It depends on `syn::ItemFn` parsing performed by `macros/lib.rs`, `proc_macro2::TokenStream`, `quote::quote`, and `::kernel::bindings` generated from C headers.

## Integration Points
This attribute is used for Rust functions called directly from C through a header. It is distinct from `EXPORT_SYMBOL_*` and from vtable function pointers. The header must be included by `rust/bindings/bindings_helper.h` so that `::kernel::bindings::name` exists.

## Risks
The macro assumes the binding name exactly matches the Rust function name. It does not validate ABI, visibility, or safety beyond Rust's type equality check. Missing bindgen declarations fail at compile time. Misusing it for vtable callbacks can create unnecessary exported symbols.

## Test/Build Signals
Primary signal is a successful kernel Rust build where the generated const block type-checks. A missing or mismatched C declaration should produce a compile error near the macro expansion.
