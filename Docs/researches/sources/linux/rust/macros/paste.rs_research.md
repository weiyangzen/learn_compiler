# Research: sources/linux/rust/macros/paste.rs

## Purpose
This file implements the kernel's limited `paste!` macro, which concatenates identifiers and literals inside `[< ... >]` groups to produce generated identifiers.

## Important APIs/Data Structures
`concat_helper` converts token segments into `(String, Span)` pairs and applies modifiers. `concat` converts a bracket-paste group into a single `Ident`. `expand` recursively walks token vectors and replaces recognized paste groups.

## Control Flow
`expand` traverses every group. A bracket group with leading `<` and trailing `>` becomes a pasted identifier using the tokens between them. Other groups are recursively expanded and rewrapped with the original delimiter and span. `concat_helper` supports identifiers, string literals with quotes removed, raw identifiers with `r#` removed, delimiter-none nested groups, and modifiers after `:`. Supported modifiers are `span`, `lower`, and `upper`. After recursion, `expand` removes invisible delimiter groups around path segments next to `::`.

## Dependencies
It depends only on `proc_macro2` token primitives. The public proc macro wrapper in `macros/lib.rs` handles conversion to and from `proc_macro::TokenStream`.

## Integration Points
Kernel macros use `paste!` for generated constants, functions, and paths where declarative macros need stable naming. The modifier system lets generated names use caller-token spans for diagnostics or name resolution.

## Risks
Unexpected tokens and unknown modifiers panic rather than returning structured `syn` diagnostics. Only identifier-like results are supported; lifetimes and documentation-string behavior from the external `paste` crate are not implemented. Span selection can affect hygiene and error locations.

## Test/Build Signals
Examples in `macros/lib.rs` cover simple prefix/suffix pasting, lowercasing, span selection, and literal concatenation. Build failures around `::` paths would indicate invisible-group cleanup regressions.
