# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/copy.cc

## Purpose
Allocator-propagation test for multimap copy construction.

## Important APIs/Data Structures
Uses `propagating_allocator` personalities to distinguish non-propagating, propagating, and explicitly supplied-allocator copy-construction behavior.

## Control Flow
Three small test functions build a source multimap, copy-construct a destination under different allocator rules, and verify the source and destination personalities after the operation.

## Dependencies
System/library headers: <map>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It is one part of the broader allocator-behavior cluster that covers copy, move, assignment, swap, and noexcept semantics for multimap.

## Risks
The test emphasizes allocator state rather than iterator validity or large-tree behavior, so it is intentionally narrow in runtime shape.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
