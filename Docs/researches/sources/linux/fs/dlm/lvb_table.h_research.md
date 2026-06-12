# Research: sources/linux/fs/dlm/lvb_table.h

## Purpose
This header declares the lock value block operation compatibility table used by DLM lock mode logic.

## Important APIs/Data Structures
The only exported data object is `extern const int dlm_lvb_operations[8][8]`, an 8-by-8 table indexed by DLM lock modes.

## Control Flow
There is no control flow in this header. Consumers include it to test whether a lock mode transition or operation needs LVB handling.

## Dependencies
It depends on DLM's lock mode numbering being stable and bounded to the table dimensions.

## Integration Points
`user.c` includes this header as part of the userspace lock operation path. The actual table definition must be supplied by another DLM compilation unit.

## Risks
Because the declaration exposes a fixed matrix shape, lock mode additions or renumbering would require synchronized updates to the definition and all indexing code.

## Test/Build Signals
Link-time resolution confirms the table is defined exactly once. Runtime validation is indirect: lock requests involving value blocks should produce expected AST results and not index outside the 8-by-8 matrix.
