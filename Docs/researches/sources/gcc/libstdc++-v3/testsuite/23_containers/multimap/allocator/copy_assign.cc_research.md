# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/copy_assign.cc

## Purpose
Allocator-propagation and storage-reuse test for multimap copy assignment.

## Important APIs/Data Structures
Combines `propagating_allocator` personality checks with `tracker_allocator` counters that observe allocation and construction activity during assignment.

## Control Flow
The first two tests verify whether allocator personalities propagate, while the third records allocation and construct counts before and after `v1 = v2` to prove node reuse instead of reallocation.

## Dependencies
System/library headers: <map>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It complements `allocator/copy.cc` by moving from constructor semantics to assignment semantics and by adding a concrete performance-oriented signal.

## Risks
The no-allocation expectation is tuned to a small equal-sized scenario and should not be read as a general proof for all copy assignments.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
