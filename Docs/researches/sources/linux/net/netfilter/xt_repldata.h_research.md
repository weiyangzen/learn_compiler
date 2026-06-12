# Research: sources/linux/net/netfilter/xt_repldata.h

## Purpose
`xt_repldata.h` provides compile-time helper replacement data for x_tables table setup paths.

## Important APIs/data structures
The header defines table replacement helper data using x_tables replacement structures and alignment conventions. It is a header-only support file, not a module.

## Control flow
There is no packet-path control flow. Including code uses the replacement data at compile time or table initialization time so x_tables can validate an empty or default replacement layout.

## Dependencies
Dependencies are x_tables table replacement definitions and the including source file's context.

## Integration points
The integration point is inclusion by x_tables table implementations that need canonical replacement data. It participates in build-time composition rather than module registration.

## Risks
Replacement layouts are ABI-sensitive. Alignment, hook offsets, entry sizes, and target offsets must match x_tables validation expectations. Header-only definitions must avoid unintended duplicate symbols.

## Test/build signals
Build signals are successful compilation of including table files and successful registration of tables using the replacement data. Runtime tests should create default tables and verify x_tables replacement validation accepts their layout.
