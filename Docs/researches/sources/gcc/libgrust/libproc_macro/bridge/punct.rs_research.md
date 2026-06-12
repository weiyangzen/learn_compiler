# Research: sources/gcc/libgrust/libproc_macro/bridge/punct.rs

## Purpose
Rust bridge representation for punctuation tokens and their spacing relation to adjacent punctuation.

## Important APIs/Data Structures
Defines `Punct` with `ch`, `spacing`, and `span`, plus constructors, accessors, and `Display` formatting.

## Control Flow
Construction stores the code point and spacing, `Display` converts `u32` back to `char`, and spacing `Alone` causes an extra printed space before the character to separate tokens.

## Dependencies
Depends on `Span`, `Spacing`, conversion traits, and formatting support.

## Integration Points
Integrates into token trees and the public `proc_macro::Punct` wrapper.

## Risks
`set_span` is a stub that ignores updates, and the display logic’s leading space for `Alone` is a formatting convenience rather than a faithful token pretty-printer, so textual round-trips can be surprising.

## Test/Build Signals
Build signals are trait impls and plain data layout only; no tests are present.
