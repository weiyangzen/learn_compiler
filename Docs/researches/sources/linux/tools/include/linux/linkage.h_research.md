# Research: sources/linux/tools/include/linux/linkage.h

## Purpose
Defines minimal assembly symbol linkage macros for tools builds.

## Important APIs/data structures
`SYM_FUNC_START`, `SYM_FUNC_END`, `SYM_DATA_START`, `SYM_DATA_START_LOCAL`, and `SYM_DATA_END`.

## Control flow
Start macros emit `.globl` where appropriate and a label; end macros expand to nothing.

## Dependencies
Includes `linux/export.h`.

## Integration points
Used by assembly sources and CFI type macros that expect kernel linkage names.

## Risks
The macros omit size/type annotations present in richer kernel linkage headers, which may reduce object metadata fidelity.

## Test/build signals
Assemble files using these macros and inspect symbol visibility when needed.
