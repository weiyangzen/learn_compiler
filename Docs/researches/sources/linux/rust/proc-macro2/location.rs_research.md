# Research: sources/linux/rust/proc-macro2/location.rs

## Purpose
This file defines the source-location coordinate type used when `proc-macro2` is built with span location support.

## Important APIs/data structures
The sole public type is `LineColumn`, a `Copy`, `Clone`, `Debug`, `PartialEq`, `Eq`, and `Hash` struct containing `line: usize` and `column: usize`. Lines are documented as 1-indexed, while columns are 0-indexed UTF-8 character offsets.

## Control flow
There is no runtime algorithm beyond ordering. `Ord::cmp` compares by line and then by column using `then`. `PartialOrd::partial_cmp` always returns `Some(self.cmp(other))`.

## Dependencies
The file depends only on `core::cmp::Ordering`. It is included from `lib.rs` behind the `span_locations` configuration and re-exported as `proc_macro2::LineColumn`.

## Integration points
`Span::start` and `Span::end` in the public API return this type. The wrapper implementation converts compiler `Span` line and column data into `LineColumn`; the fallback implementation uses local parsed offsets to provide stable values outside procedural macros.

## Risks
The column unit is UTF-8 characters rather than bytes, which matters for consumers correlating spans with byte offsets. Procedural macro contexts may return placeholder locations depending on toolchain and probe configuration.

## Test/build signals
The type is gated by `span_locations` and has rustdoc `doc(cfg(feature = "span-locations"))` decoration. There are no local tests; build coverage comes from span-location users compiling successfully.
