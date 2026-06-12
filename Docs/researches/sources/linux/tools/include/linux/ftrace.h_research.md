# Research: sources/linux/tools/include/linux/ftrace.h

## Purpose
Empty compatibility header for ftrace includes in tools builds.

## Important APIs/data structures
No local ftrace definitions.

## Control flow
Only include guards.

## Dependencies
None.

## Integration points
Allows sources with optional ftrace annotations to compile when those annotations are not needed by tools.

## Risks
Real ftrace APIs are unavailable.

## Test/build signals
Compile-only include resolution.
