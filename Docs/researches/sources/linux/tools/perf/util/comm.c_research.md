# Research: sources/linux/tools/perf/util/comm.c

## Purpose
Implements reference-counted command-name storage for perf threads and comm events, with string interning to reduce duplicate allocations.

## Important APIs/data structures
Exports `comm__new`, `comm__override`, `comm__free`, and `comm__str`. Internal `comm_str` stores a refcount and flexible string. `_comm_strs` is a sorted intern table protected by an rwsem.

## Control flow
`comm_strs__get` initializes the global table once. New or overridden comms call `comm_strs__findnew`, which searches under read lock, then creates and sorted-inserts under write lock if absent. `comm_str__put` releases references and removes interned strings from the table when only the table reference remains.

## Dependencies
Depends on Linux refcount, zalloc, rwsem, rc-check helpers, pthread once, and `reallocarray`.

## Integration points
Used by thread/process tracking to attach timestamped command names and exec markers to thread histories.

## Risks
The intern table removal path recursively calls `comm_str__put` on the table entry and depends on refcount invariants. Sorted array operations must preserve order for `bsearch`. `comm__override` marks exec sticky when the new event is exec.

## Test/build signals
Test duplicate string interning, override, freeing last references, concurrent find/new paths, and sorted insertion growth.
