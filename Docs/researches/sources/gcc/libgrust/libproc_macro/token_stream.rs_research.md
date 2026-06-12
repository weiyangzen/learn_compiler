# Research: sources/gcc/libgrust/libproc_macro/token_stream.rs

## Purpose
Public iterator implementation details for `TokenStream`, converting the bridge-owned raw buffer into idiomatic Rust iteration.

## Important APIs/Data Structures
Defines `IntoIter { current, end }` and implements `Iterator` plus `IntoIterator for TokenStream`.

## Control Flow
Iteration advances raw pointers until `current == end`, reads token trees out of the bridge buffer by value, and reports size hints from pointer arithmetic.

## Dependencies
Depends on the private bridge token-tree layout, public `TokenStream`, public `TokenTree`, and `TryInto` conversions.

## Integration Points
Integrates the low-level bridge buffer with the high-level collection and `for` loop behavior macro authors expect.

## Risks
Pointer arithmetic and `ptr::read` make this safety-sensitive; if the bridge misreports `size` or layout, iteration can overread or double-move token trees, and `size_hint` counts bytes rather than elements in the current implementation, which is a logical bug.

## Test/Build Signals
Build signals are the iterator trait impls; there are no tests catching the count and size-hint issue.
