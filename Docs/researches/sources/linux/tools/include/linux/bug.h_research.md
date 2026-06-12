# Research: sources/linux/tools/include/linux/bug.h

## Purpose
Provides a compile-time `BUILD_BUG_ON_ZERO` expression for tools code.

## Important APIs/data structures
`BUILD_BUG_ON_ZERO(e)`.

## Control flow
The macro creates a bitfield with negative width when the expression is true, causing compilation to fail; otherwise the expression has a size value usable in constant expressions.

## Dependencies
Standalone header using C `sizeof` and bitfield rules.

## Integration points
Used by older kernel-derived macros and constant validation paths, including hweight wrappers in this subset.

## Risks
This local definition differs from `linux/build_bug.h`'s richer message-aware variant, so include ordering can affect diagnostics.

## Test/build signals
Compile-only tests should verify false conditions compile and true conditions fail in expected contexts.
