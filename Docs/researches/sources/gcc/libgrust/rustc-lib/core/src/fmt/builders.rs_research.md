# Research: sources/gcc/libgrust/rustc-lib/core/src/fmt/builders.rs

## Purpose
This file implements the builder helpers behind `Formatter::debug_struct`, `debug_tuple`, `debug_list`, `debug_set`, and `debug_map`. Its job is to make manual `Debug` implementations ergonomic while preserving standard formatting and pretty-print behavior.

## Important APIs/data structures
- Internal indentation helpers:
  - `PadAdapter<'buf, 'state>`
  - `PadAdapterState { on_newline: bool }`
- Public builder types:
  - `DebugStruct`
  - `DebugTuple`
  - `DebugSet`
  - `DebugList`
  - `DebugMap`
- Internal shared state:
  - `DebugInner` for sequence-like builders
- Construction helpers:
  - `debug_struct_new`
  - `debug_tuple_new`
  - `debug_set_new`
  - `debug_list_new`
  - `debug_map_new`
- Key methods:
  - `field`, `entry`, `entries`, `key`, `value`, `finish`, `finish_non_exhaustive`

## Control flow
- Builders eagerly write opening tokens (`Foo`, `{`, `[`, etc.) when constructed.
- Each `field`/`entry` appends content through `fmt::Debug::fmt`, tracking whether delimiters or line breaks are needed.
- Pretty mode is driven by `Formatter::alternate()`. When enabled, `PadAdapter` inserts four-space indentation at line starts and builders emit trailing commas/newlines.
- `DebugMap` tracks `has_key` and `has_fields` separately so partial key/value pairs can be detected; misuse panics.
- `finish` methods close delimiters and return any accumulated formatting error.

## Dependencies
- Uses `crate::fmt::{self, Debug, Formatter}` and the local `fmt::Write` trait.
- Depends on `Default` for `PadAdapterState`.
- No external modules beyond the `fmt` subsystem.

## Integration points
- Re-exported publicly by `fmt/mod.rs` as part of the standard debug-builder API.
- Called by `Formatter` convenience methods in `fmt/mod.rs`.
- Manual `Debug` impls across the ecosystem rely on these builders for stable formatting conventions, though the resulting textual format itself is documented as not stable across Rust versions.

## Risks
- `DebugMap::key`/`value` ordering is stateful and intentionally panics on misuse.
- Pretty-print indentation is line-sensitive; bugs in `PadAdapter` would corrupt nested formatting layout broadly.
- Builders store and propagate a single `fmt::Result`; later method calls may silently no-op except for state updates after an earlier failure, so the finishing path matters.

## Test/build signals
- Rich doctest coverage is embedded for every builder API, signaling behavior is verified through formatting examples.
- The entire file is runtime formatting logic, so ordinary unit/doctest coverage is more meaningful here than compiler integration tests.
- `#[must_use]` annotations indicate misuse prevention is part of the API design.
