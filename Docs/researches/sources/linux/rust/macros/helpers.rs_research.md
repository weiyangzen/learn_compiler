# Research: sources/linux/rust/macros/helpers.rs

## Purpose
This file contains small shared utilities for the kernel procedural macro crate. It centralizes ASCII string validation, source file discovery, and filtering of `#[cfg]` attributes.

## Important APIs/Data Structures
`AsciiLitStr` wraps `syn::LitStr` and implements `Parse` plus `ToTokens`. Its `value()` method returns the parsed string. `file()` returns the current macro call-site file path using the available rustc span API. `gather_cfg_attrs` returns an iterator over attributes whose path is `cfg`.

## Control Flow
Parsing `AsciiLitStr` reads a string literal and rejects it if `value().is_ascii()` is false. `file()` switches between `Span::source_file().path()` and `Span::file()` using `CONFIG_RUSTC_HAS_SPAN_FILE`. `gather_cfg_attrs` is a simple iterator filter used by other macro expanders.

## Dependencies
The module depends on `syn` for parsing and spans, `quote::ToTokens`, `proc_macro2::TokenStream`, and rustc proc-macro span features gated by kernel configuration symbols.

## Integration Points
`module.rs` uses `AsciiLitStr` for module names, licenses, aliases, firmware, and namespace metadata. `kunit.rs` uses `file()` for assertion reporting. `vtable.rs` uses `gather_cfg_attrs` to mirror conditional compilation onto generated constants.

## Risks
ASCII validation is stricter than Rust string literals generally allow, so callers must choose this type only where kernel metadata requires ASCII. `file()` depends on compiler feature configuration and can affect KUnit diagnostics. `gather_cfg_attrs` only recognizes direct `cfg` paths, not helper attributes that may expand into cfgs.

## Test/Build Signals
Compile failures for non-ASCII module metadata validate `AsciiLitStr`. KUnit wrapper generation validates `file()`. Vtable tests with cfg-gated methods validate cfg attribute preservation.
