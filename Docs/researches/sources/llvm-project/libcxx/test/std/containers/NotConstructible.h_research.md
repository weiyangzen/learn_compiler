# Research: sources/llvm-project/libcxx/test/std/containers/NotConstructible.h

## Purpose
Fixture header defining a type that should not be publicly constructed or copied, for negative container construction and lookup scenarios.

## Important APIs/Data Structures
`NotConstructible` hides copy construction and assignment, exposes no public constructors, provides an equality operator, and specializes `std::hash<NotConstructible>`.

## Control Flow
The file has no algorithmic flow beyond fixed equality and hash operations; its behavior is mainly enforced by access control during instantiation.

## Dependencies
Depends on `functional`.

## Integration Points
Used by container tests to ensure APIs do not accidentally require constructing or copying keys or values in constrained contexts.

## Risks
Public construction or assignment would erase the fixture purpose; the constant hash is intentional and not a performance model.

## Test/Build Signals
Expected build successes or failures in dependent tests are the signal.
