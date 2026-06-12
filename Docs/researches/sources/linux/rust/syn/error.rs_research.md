# Research: sources/linux/rust/syn/error.rs

## Purpose

This file implements Syn's parser error type, including span-aware diagnostics, conversion to `compile_error!`, error combination, formatting, cloning, and iteration over combined errors. It is the central error result type used throughout parser implementations.

## Important APIs and Data Structures

- `pub type Result<T> = std::result::Result<T, Error>` is the parser result alias.
- `Error` stores one or more `ErrorMessage` values.
- `ErrorMessage` stores a `ThreadBound<SpanRange>` and message string.
- `SpanRange` stores start and end spans without using `Range<Span>`, keeping it `Copy`.
- `Error::new`, `new_spanned`, `span`, `to_compile_error`, `into_compile_error`, and `combine` form the main public API.
- Internal helpers `new_at` and `new2` build cursor-position and range-spanned errors for parsers.
- `IntoIter` and `Iter` expose combined errors as individual `Error` values.

## Control Flow

`Error::new` creates a single-message error at one span. `new_spanned` tokenizes an AST node, uses the first and last token spans as a range, and stores that range in a thread-bound wrapper. `span` joins the stored range when accessed on the originating thread and falls back to call-site span otherwise. `to_compile_error` maps every message to a token stream invoking `::core::compile_error!` with the diagnostic string, using start spans for the path and end span for the literal/group.

Error combination appends message vectors. Formatting shows only the first message for `Display`, while `Debug` prints either one message or a list. Iteration splits a combined error back into one-message `Error` values.

## Dependencies

This module depends on `proc_macro2` token types, `LexError`, and `Span`; on `quote::ToTokens` when printing is enabled; on `ThreadBound` to keep span access safe across threads; and on parser cursor helpers when parsing is enabled. It also implements standard traits from `fmt`, `std::error::Error`, `Clone`, `From<LexError>`, and iterator traits.

## Integration Points

Every parser module uses `crate::error::Result` and constructs `Error` values through `ParseStream::error`, `Error::new`, `new_spanned`, or internal helpers. Procedural macro entry points rely on `to_compile_error` and `into_compile_error` to report diagnostics without panicking. Combined errors support parsers or macro expansions that want to emit multiple diagnostics at once.

## Risks

Span thread affinity is a core constraint: consumers get call-site spans if they inspect an error on another thread. `Display` intentionally reports only the first message, so callers that combine errors must use `to_compile_error` or iteration to preserve all diagnostics. `new_spanned` depends on `ToTokens`; when printing is disabled, that constructor is unavailable.

## Test and Build Signals

Signals include compile-error token shape tests, combined-error iteration tests, `Send + Sync` compile checks, `LexError` conversion tests, and cross-feature builds with and without `printing` and `parsing`. Procedural macro integration tests should confirm `parse_macro_input!` emits usable compiler diagnostics.
