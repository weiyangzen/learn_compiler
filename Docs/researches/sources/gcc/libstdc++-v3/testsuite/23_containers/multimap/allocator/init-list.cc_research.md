# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/init-list.cc

## Purpose
Performance-oriented regression test for initializer-list assignment on multimap.

## Important APIs/Data Structures
Uses `tracker_allocator_counter` to observe whether assigning a same-sized initializer list reuses existing storage instead of allocating again.

## Control Flow
The test first establishes nonzero allocation and construction counts, then assigns another two-element initializer list and checks that only construction count rises while allocation count stays fixed.

## Dependencies
System/library headers: <map>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It complements copy-assignment and move-assignment allocator tests by covering the initializer-list assignment path explicitly.

## Risks
The result is intentionally scenario-specific and reflects both semantic correctness and an implementation-efficiency expectation.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
