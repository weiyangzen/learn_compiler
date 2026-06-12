# Research: sources/linux/tools/include/linux/container_of.h

## Purpose
Defines the standard kernel `container_of` macro for deriving an enclosing structure pointer from a member pointer.

## Important APIs/data structures
`container_of(ptr, type, member)` if not already defined.

## Control flow
The macro type-checks the member pointer through a temporary and subtracts `offsetof(type, member)` from the member address.

## Dependencies
Requires `offsetof` to be available from included standard or kernel headers before use.

## Integration points
Used by list, hlist, and many object embedding patterns in tools code.

## Risks
Passing a pointer that is not actually embedded in the specified type/member yields invalid pointer arithmetic. Type checking is compile-time only and limited by casts.

## Test/build signals
Compile tests for expected member types and runtime list/container smoke tests.
