# Research: sources/linux/tools/include/linux/export.h

## Purpose
Stubs Linux export macros under the `linux/` include namespace.

## Important APIs/data structures
`EXPORT_SYMBOL(sym)` and `EXPORT_SYMBOL_GPL(sym)` expand to nothing.

## Control flow
No runtime flow.

## Dependencies
Standalone header.

## Integration points
Used by kernel-derived code and `linux/linkage.h` where export annotations are present but module metadata is not needed.

## Risks
No export metadata is emitted in tools builds.

## Test/build signals
Compile-only coverage is sufficient.
