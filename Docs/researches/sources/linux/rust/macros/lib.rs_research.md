# Research: sources/linux/rust/macros/lib.rs

## Purpose
This is the public entry point for the kernel procedural macro crate. It exposes macros for kernel modules, vtable metadata, exported functions, kernel formatting, identifier concatenation, identifier pasting, and KUnit test registration.

## Important APIs/Data Structures
Public proc macros are `module!`, `#[vtable]`, `#[export]`, `fmt!`, `concat_idents!`, `paste!`, and `#[kunit_tests]`. The file also declares internal modules: `concat_idents`, `export`, `fmt`, `helpers`, `kunit`, `module`, `paste`, and `vtable`.

## Control Flow
Each public function parses input using `syn::parse_macro_input!` where applicable, dispatches to the matching helper module, converts helper errors into `compile_error!`, and returns a `proc_macro::TokenStream`. `paste!` directly converts into `proc_macro2`, recursively mutates token vectors, then converts back.

## Dependencies
The crate depends on `proc_macro`, `syn`, `proc_macro2`, `quote`, and compiler feature gates tied to kernel configuration such as span file support and `extract_if`.

## Integration Points
The macros are consumed by Rust-for-Linux kernel code. `module!` binds Rust modules to kernel load/init metadata. `#[vtable]` helps map Rust traits onto nullable C vtable entries. `#[export]` verifies header-callable Rust functions. `fmt!` supports logging. `kunit_tests` registers test suites.

## Risks
This file is a thin dispatcher, so most behavioral risk lives in submodules. Still, feature-gate drift with rustc versions can break the whole proc macro crate. Public documentation in this file defines expected syntax, so helper behavior must stay aligned with these docs.

## Test/Build Signals
A kernel Rust build exercises macro crate compilation. Documentation examples and downstream module, logging, vtable, export, paste, and KUnit users provide expansion coverage.
