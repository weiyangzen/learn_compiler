# Research: sources/gcc/libgrust/libproc_macro/literal.rs

## Purpose
Public `proc_macro::Literal` wrapper that re-exposes constructor helpers and parsing on top of the bridge literal implementation.

## Important APIs/Data Structures
Defines `Literal(pub(crate) bridge::literal::Literal)` and a large family of integer, float, string, and byte-string constructors, along with span accessors and `FromStr`.

## Control Flow
Each constructor forwards to the bridge, span methods wrap the bridge span, and parsing delegates to the bridge parser while preserving `LexError` behavior.

## Dependencies
Depends on `bridge`, public `Span`, formatting traits, and the outer `LexError` type.

## Integration Points
Integrates as the public literal-building surface for procedural macros and token-stream assembly.

## Risks
Any formatting or parsing discrepancy in the bridge becomes public API behavior; the wide constructor surface increases maintenance burden if suffix or escaping rules change.

## Test/Build Signals
Build signals are the extensive constructor set and trait impls; no dedicated tests are present in the file.
