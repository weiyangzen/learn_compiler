# Research: sources/linux/rust/macros/fmt.rs

## Purpose
This file implements the kernel `fmt!` proc macro helper. It wraps format arguments in `::kernel::fmt::Adapter` so kernel logging gets kernel-specific formatting behavior while preserving normal `format_args!` syntax.

## Important APIs/Data Structures
The main API is `fmt(input: TokenStream) -> TokenStream`. It uses a `BTreeSet` to collect implicit named arguments found in the first format string literal and `proc_macro2` token streams to rewrite explicit arguments.

## Control Flow
Expansion first checks that the first token is a string literal. If not, it returns the input unchanged. It scans the literal for `{name}` fields, ignoring escaped braces and numeric positional fields. It then walks the remaining tokens, splitting arguments on commas and the first `=` in each argument. Positional and explicit named values are wrapped as `Adapter(&(value))`. Any named placeholders not provided explicitly are appended as `, name = Adapter(&name)`. Finally it emits `::core::format_args!(...)`.

## Dependencies
It depends on `proc_macro2` for token inspection, `quote_spanned` for output spans, and `::kernel::fmt::Adapter` at expansion sites.

## Integration Points
The macro is an implementation detail for kernel logging macros such as `pr_info!`. It bridges Rust formatting with kernel constraints and automatically handles locally bound named arguments.

## Risks
The format-string scanner is intentionally lightweight and does not implement a full Rust format parser. Complex format syntax could expose edge cases, especially around braces or assignment tokens in macro arguments. Wrapping with references changes formatting through `Adapter`, so downstream traits must match kernel formatting expectations.

## Test/Build Signals
Build signals come from logging macro expansions that compile into `format_args!`. Useful tests include positional arguments, explicit named arguments, implicit named captures, escaped braces, and expressions containing `=`.
