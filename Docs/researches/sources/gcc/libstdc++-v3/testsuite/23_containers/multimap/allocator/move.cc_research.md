# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/move.cc

## Purpose
Allocator-aware move-construction test for multimap.

## Important APIs/Data Structures
Uses `uneq_allocator` personalities to distinguish plain move construction from move construction that also supplies a different allocator.

## Control Flow
One path saves an iterator before moving and verifies it now points into the destination, while the other path checks that explicitly different allocator personalities remain distinct after construction.

## Dependencies
System/library headers: <map>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It covers the constructor side of allocator-aware move behavior and pairs naturally with move-assignment and move-construction-with-string tests.

## Risks
The runtime shape is small and focuses on allocator identity plus a minimal iterator/content sanity check.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
