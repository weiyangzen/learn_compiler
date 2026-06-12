# Research: sources/linux/tools/include/asm/export.h

## Purpose
Stubs kernel symbol export macros for tools builds.

## Important APIs/data structures
`EXPORT_SYMBOL(x)` and `EXPORT_SYMBOL_GPL(x)` expand to nothing.

## Control flow
No runtime flow; exports are erased at preprocessing time.

## Dependencies
Standalone guarded header.

## Integration points
Lets shared kernel-derived sources compile in userspace tools without module export infrastructure.

## Risks
Any code that expects actual export metadata will not get it in the tools build.

## Test/build signals
Compile-only coverage is sufficient; symbol table tests should not expect export sections from this header.
