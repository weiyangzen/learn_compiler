# Research: sources/linux/tools/include/linux/moduleparam.h

## Purpose
Stubs module parameter description macros for tools builds.

## Important APIs/data structures
`MODULE_PARM_DESC(parm, desc)` expands to nothing.

## Control flow
No runtime behavior.

## Dependencies
Standalone header.

## Integration points
Preserves source compatibility for module parameter documentation annotations.

## Risks
Parameter descriptions are not emitted into metadata.

## Test/build signals
Compile-only coverage.
