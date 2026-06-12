# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/move_cons.cc

## Purpose
Move-construction regression test with a different allocator and a nontrivial mapped type.

## Important APIs/Data Structures
Uses `uneq_allocator` plus `std::string` payloads to ensure both allocator identity and user data survive the move.

## Control Flow
The test constructs a source multimap containing one long string, move-constructs a destination with a different allocator, then checks allocator personalities, source emptiness, and destination value preservation.

## Dependencies
System/library headers: <map>, <string>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It deepens the plain move-construction test by exercising nested dynamic allocation in the mapped object.

## Risks
The scenario remains single-element, so it does not speak to multi-node rebalancing or duplicate-key ordering after allocator-aware moves.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
