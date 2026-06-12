# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/minimal.cc

## Purpose
Checks multimap compatibility with a minimal allocator model and its reported `max_size()` relationship.

## Important APIs/Data Structures
Instantiates `std::multimap` with `SimpleAllocator`, performs a tiny assignment, and compares container `max_size()` against allocator-traits `max_size()`.

## Control Flow
The runtime helper verifies that container `max_size()` is smaller than allocator `max_size()` because node overhead matters for tree containers.

## Dependencies
System/library headers: <map>, <memory>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It complements the default-allocator capacity regression by confirming the same broad capacity principle under a stripped-down custom allocator.

## Risks
The file checks one inequality rather than the exact internal formula and does not explore allocator propagation or deallocation semantics.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
