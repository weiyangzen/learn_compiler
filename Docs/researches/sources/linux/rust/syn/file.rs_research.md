# Research: sources/linux/rust/syn/file.rs

## Purpose

This file defines the AST node for a complete Rust source file. It stores an optional shebang, inner attributes, and top-level items, and provides parsing and printing for full-file syntax.

## Important APIs and Data Structures

- `File` stores `shebang: Option<String>`, `attrs: Vec<Attribute>`, and `items: Vec<Item>`.
- `Parse for File` reads inner attributes and then parses items until the input stream is empty.
- `ToTokens for File` prints inner attributes followed by all top-level items.

## Control Flow

Parsing constructs `File` with `shebang: None`, parses inner attributes from the start of the stream, then loops while the stream is non-empty and pushes parsed `Item` values. Printing appends filtered inner attributes and then appends every item in order.

## Dependencies

The file depends on `Attribute` and `Item`. Parsing depends on `Parse` and `ParseStream`; printing depends on `FilterAttrs`, `quote::ToTokens`, and `TokenStreamExt`.

## Integration Points

`File` is the return type for full-source parsing through `parse_file`. It is the top-level container used by tools that want to inspect or transform whole Rust files rather than individual items or expressions. The `Item` parser supplies almost all detailed grammar below this node.

## Risks

The local parser sets `shebang` to `None`; shebang extraction must therefore happen before this `Parse` implementation or in a higher-level helper. Any caller invoking `Parse for File` directly should not expect shebang preservation. Printing also omits shebang output and only emits attributes and items.

## Test and Build Signals

Signals include `parse_file` integration tests for shebang handling, direct `File` parser tests for inner attributes and multiple items, and quote round-trip tests for top-level item ordering. This type is gated for `full`, so full-feature builds are required for meaningful coverage.
