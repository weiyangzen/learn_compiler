# Research: sources/gcc/libgrust/libformat_parser/generic_format_parser/src/lib.rs

## Purpose
Core recursive-descent parser for Rust format strings and inline-assembly templates, plus the diagnostic metadata needed by the compiler front end.

## Important APIs/Data Structures
Defines `Parser`, `Piece`, `Argument`, `FormatSpec`, `Position`, `Count`, `InnerSpan`, `InnerWidthMapping`, `ParseError`, and helper traits such as the stable backport `OptionIsSomeAndExt`.

## Control Flow
`Parser::next` tokenizes literal segments and brace-delimited arguments, `argument` dispatches to `position` and either `format` or `inline_asm`, width and span remapping are derived from source-literal analysis, and errors accumulate in `errors` rather than panicking.

## Dependencies
Depends on `unicode-xid`, standard-library iterators and string handling, and compiler-facing conventions copied from rustc such as relative spans and width-mapping behavior.

## Integration Points
Integrates upward into the FFI crate via `collect_pieces`, and conceptually mirrors rustc’s format parsing so GCC Rust can share diagnostics and semantics.

## Risks
Several FIXME blocks and the stubbed `unescape_string` mean source-literal span synthesis is incomplete; unsupported constructs are recovered heuristically, so diagnostics may diverge from upstream rustc behavior.

## Test/Build Signals
Build signals include strict lint attributes and the explicit stable-compiler constraint; tests are commented out, so confidence comes mainly from successful integration and consumer behavior.
