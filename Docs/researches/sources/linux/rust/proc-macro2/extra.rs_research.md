# Research: sources/linux/rust/proc-macro2/extra.rs

## Purpose
This file contains `proc-macro2` APIs that do not directly correspond to compiler `proc_macro` APIs but are needed by the crate, including span invalidation and compact delimiter span handling.

## Important APIs/Data Structures
`invalidate_current_thread_spans` clears fallback source-map state under `span_locations`. `DelimSpan` stores a group's joined, opening, and closing spans. `DelimSpanEnum` holds either compiler spans when wrapping proc_macro or a fallback span.

## Control Flow
`DelimSpan::new` extracts compiler `span`, `span_open`, and `span_close` when available, otherwise stores the fallback group span. `join`, `open`, and `close` convert stored spans back into public `Span` values. For fallback spans, open and close are approximated with `first_byte` and `last_byte`.

## Dependencies
It depends on `fallback`, `imp`, auto-trait marker state, `Span`, and `core::fmt`.

## Integration Points
Group span APIs in proc-macro2 use `DelimSpan` to report delimiter-specific spans. Source-map invalidation is used by large parsers that process more than 4 GiB of Rust source on one thread.

## Risks
Calling `invalidate_current_thread_spans` from a procedural macro panics and invalidates existing spans on the current thread. Fallback delimiter open/close spans are approximations based on byte ranges. Conditional compilation must match the active implementation mode.

## Test/Build Signals
Span-location tests should cover group join/open/close for compiler and fallback modes. Large-source workloads can validate invalidation prevents 32-bit location wraparound issues.
