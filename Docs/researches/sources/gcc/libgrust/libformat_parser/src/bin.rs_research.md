# Research: sources/gcc/libgrust/libformat_parser/src/bin.rs

## Purpose
Tiny CLI harness for manually invoking the Rust-side `collect_pieces` API on a single command-line format string.

## Important APIs/Data Structures
Uses `libformat_parser::rust::collect_pieces`, `std::env::args`, and `dbg!` to print parsed pieces.

## Control Flow
`main` reads the first positional argument, calls `collect_pieces` with default `None` style and snippet data plus `ParseMode::Format`, and dumps the resulting vector for inspection.

## Dependencies
Depends on the root `libformat_parser` library crate and the standard library.

## Integration Points
Integrates as the manifest-declared `format_parser_test` binary for local debugging of parser behavior outside the GCC driver.

## Risks
It unwraps the first CLI argument and therefore crashes on missing input; it is strictly a debug tool, not a resilient interface.

## Test/Build Signals
Build signals come from the explicit `[[bin]]` target in `Cargo.toml`; there are no automated tests in the file.
