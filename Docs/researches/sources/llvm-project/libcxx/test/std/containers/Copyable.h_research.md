# Research: sources/llvm-project/libcxx/test/std/containers/Copyable.h

## Purpose
Small fixture header providing a minimal user-defined type that is copyable by implicit special members.

## Important APIs/Data Structures
The only data structure is empty class `Copyable`; it relies on compiler-generated construction, copy, assignment, and destruction.

## Control Flow
There is no executable flow. Including the guarded header makes the type available to container tests.

## Dependencies
Depends on no explicit includes; the include guard is `COPYABLE_H`.

## Integration Points
Used by container tests that need a named copyable element type without extra semantics.

## Risks
Adding state or custom special members would change triviality and copyability assumptions in dependent tests.

## Test/Build Signals
Clean inclusion across language modes is the build signal; behavioral signals are indirect through tests that instantiate containers with `Copyable`.
