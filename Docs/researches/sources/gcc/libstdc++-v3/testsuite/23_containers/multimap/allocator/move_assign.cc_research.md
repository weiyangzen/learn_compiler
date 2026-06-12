# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/move_assign.cc

## Purpose
Allocator-aware move-assignment test for multimap, including a storage-reuse case.

## Important APIs/Data Structures
Uses propagating and non-propagating allocators for personality checks, then a tracker-backed allocator to verify that a non-propagating move assignment avoids extra allocation.

## Control Flow
Two helpers check allocator personality movement and iterator transfer, while the third records allocation and construction counts around a move assignment between same-sized containers.

## Dependencies
System/library headers: <map>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It rounds out the move-behavior cluster and captures both semantic and implementation-efficiency expectations for the assignment path.

## Risks
As with other tracker-based tests, the no-allocation requirement is scenario-specific and reflects libstdc++'s intended strategy as well as correctness.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
