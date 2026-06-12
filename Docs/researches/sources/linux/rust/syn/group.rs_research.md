# Research: sources/linux/rust/syn/group.rs

## Purpose

`group.rs` implements Syn's delimiter parsing helpers and public macros for extracting parenthesized, braced, and bracketed content from a `ParseStream`. It also supports invisible groups under `full` or `derive` for AST nodes that preserve `Delimiter::None`.

## Important APIs/Data Structures

- Hidden wrapper structs `Parens<'a>`, `Braces<'a>`, `Brackets<'a>`, and feature-gated `Group<'a>`, each containing a delimiter token and nested `ParseBuffer<'a>`.
- Hidden parse functions `parse_parens`, `parse_braces`, `parse_brackets`, and crate-visible `parse_group`.
- Internal `parse_delimited` helper that handles all delimiter kinds.
- Exported macros `parenthesized!`, `braced!`, and `bracketed!`, which bind a nested parse buffer and return the delimiter token.

## Control Flow

Each parse function calls `parse_delimited` with a `proc_macro2::Delimiter`. `parse_delimited` uses `ParseBuffer::step` to inspect the current cursor. If the cursor begins with the expected group, it builds a nested cursor with `advance_step_cursor`, creates a new parse buffer scoped to the group's closing span, and returns the delimiter span plus content while advancing the outer cursor to the rest. If the expected delimiter is missing, it returns a cursor error with delimiter-specific text.

The exported macros wrap these helpers in parser-friendly control flow. On success they assign the nested content variable and yield the delimiter token. On failure they immediately return the parsing error from the caller's parse function.

## Dependencies

The file depends on Syn's `Result`, `ParseBuffer`, token delimiter types, and private parse-buffer constructors. It uses `proc_macro2::Delimiter` and `proc_macro2::extra::DelimSpan` to preserve delimiter spans. The macros depend on `$crate::__private` reexports so they work for downstream users after macro expansion.

## Integration Points

These macros are foundational for Syn parsers throughout the crate. Parsers use `parenthesized!` for tuple-like syntax and grouped bounds, `braced!` for item bodies and struct fields, and `bracketed!` for attributes and bracketed syntax. `generics.rs` uses `parenthesized!` while parsing parenthesized trait bounds and `bracketed!` while recognizing conditional const trait bounds.

## Risks

- Incorrect cursor advancement would desynchronize the outer stream and nested content, causing hard-to-debug parser failures.
- Span handling must preserve the close delimiter scope so diagnostics point at the correct group.
- Error messages are user-facing parser diagnostics; changing them can affect tests and downstream expectations.
- The macros return early on error, so they must only be used in functions returning Syn-compatible `Result`.
- `parse_group` is feature-gated and handles invisible delimiters; using it outside supported AST modes would break builds.

## Test/Build Signals

Build signals include successful `parsing` builds with and without `full` or `derive`. Parser tests should cover successful extraction of parentheses, braces, and brackets, nested groups, wrong-delimiter diagnostics, empty groups, attribute brackets, and invisible-group handling where enabled. Span-sensitive tests should verify diagnostics use delimiter spans correctly.
