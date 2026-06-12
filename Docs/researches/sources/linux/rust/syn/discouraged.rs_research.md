# Research: sources/linux/rust/syn/discouraged.rs

## Purpose

This file provides niche parser extension traits that are intentionally exposed with caution: speculative stream advancement and parsing of any delimiter, including invisible delimiters. The documentation explains when these tools are appropriate and why they can degrade diagnostics.

## Important APIs and Data Structures

- `Speculative` adds `advance_to(&self, fork: &Self)` to commit a forked `ParseBuffer` back into the original stream.
- `AnyDelimiter` adds `parse_any_delimiter`, returning `(Delimiter, DelimSpan, ParseBuffer)`.
- The `ParseBuffer` implementation of `Speculative` manipulates cursor state and unexpected-token tracking.
- The `ParseBuffer` implementation of `AnyDelimiter` uses cursor group inspection to expose delimiter kind, delimiter spans, and nested content.

## Control Flow

`advance_to` first verifies that the fork belongs to the same parsing scope as the original stream. It then reconciles unexpected-token state between the original and forked buffers, chaining or copying state as needed to preserve group-level diagnostics. Finally, it updates the original buffer cursor to the fork cursor using an unsafe lifetime transmute that matches the parse buffer's internal cursor storage model.

`parse_any_delimiter` performs a single `step` over the cursor. If `any_group` succeeds, it creates a nested parse buffer for the group content and returns the delimiter metadata plus the rest cursor. If no group is present, it emits an "expected any delimiter" error.

## Dependencies

The module depends on `Cursor`, `ParseBuffer`, internal parse helpers (`inner_unexpected`, `advance_step_cursor`, `get_unexpected`, `new_parse_buffer`), `Unexpected`, `proc_macro2::extra::DelimSpan`, and `proc_macro2::Delimiter`. It uses `Rc<Cell<_>>` for shared unexpected-state tracking and `mem::transmute` for cursor lifetime adjustment.

## Integration Points

`Speculative` is used by parsers that need fork-try-commit behavior for ambiguous grammars. Other assigned files use it in parsing paths such as non-`full` discriminant fallback in `data.rs` and expression parsing in `expr.rs`. `AnyDelimiter` supports callers that need to treat visible and invisible groups uniformly.

## Risks

Speculative parsing can produce misleading fallback errors because the parser may discard the branch that consumed the most relevant tokens. The panic on unrelated forks is intentional but means callers must preserve fork provenance. The unsafe cursor transmute is tightly coupled to `ParseBuffer` internals and should not be changed without auditing cursor lifetime invariants.

## Test and Build Signals

Signals should include parser tests that fork, parse, commit, and then continue from the committed position; tests for panic behavior on unrelated forks; and delimiter tests covering parentheses, brackets, braces, and invisible groups. Diagnostic tests are important because unexpected-token propagation is a core part of this file's behavior.
