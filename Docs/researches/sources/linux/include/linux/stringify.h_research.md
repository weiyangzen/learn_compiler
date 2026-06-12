# Research: sources/linux/include/linux/stringify.h

## Purpose
Provides two-level preprocessor stringification so macro arguments are expanded before becoming string literals.

## Important APIs/data structures
`__stringify_1(x...)` performs raw `#x` stringification and `__stringify(x...)` expands arguments through the extra layer.

## Control flow
There is no runtime flow; preprocessing expands macros first through `__stringify()` and then stringifies the resulting token sequence.

## Dependencies
Only requires the C preprocessor.

## Integration points
Used in build metadata, inline assembly constraints, generated symbol names, diagnostics, and headers that need macro values rendered as literals.

## Risks
Stringification preserves token spelling after macro expansion, not runtime values. Whitespace and comma handling follow preprocessor rules.

## Test/build signals
Compile-time use is the signal; generated strings in module metadata or asm should match expected macro expansions.
