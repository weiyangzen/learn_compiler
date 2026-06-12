# Research: sources/linux/tools/include/linux/interrupt.h

## Purpose
Empty compatibility header for interrupt API includes.

## Important APIs/data structures
No local definitions.

## Control flow
Only include guards.

## Dependencies
None.

## Integration points
Satisfies optional includes in kernel-derived tools sources that do not use interrupt APIs.

## Risks
Any real interrupt helper use will fail to compile.

## Test/build signals
Compile-only include resolution.
