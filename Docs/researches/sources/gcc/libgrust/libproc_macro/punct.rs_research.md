# Research: sources/gcc/libgrust/libproc_macro/punct.rs

## Purpose
Public `proc_macro::Punct` wrapper and the user-facing `Spacing` enum used for punctuation token construction and inspection.

## Important APIs/Data Structures
Defines `Spacing` and `Punct(pub(crate) bridge::punct::Punct)` with methods for construction, `as_char`, `spacing`, span access, and equality against `char`.

## Control Flow
Construction forwards to the bridge, `as_char` converts the stored `u32`, and `Display` and `Debug` delegate to the bridge printer.

## Dependencies
Depends on the bridge punctuation implementation, public `Span`, and conversion traits.

## Integration Points
Integrates into public token trees and macro-generated token stream construction.

## Risks
The wrapper inherits the bridge’s weak span semantics and textual display quirks, and panics if the stored code point cannot convert back to `char`.

## Test/Build Signals
Build signals are limited to trait impls and a small API surface; no tests are embedded.
