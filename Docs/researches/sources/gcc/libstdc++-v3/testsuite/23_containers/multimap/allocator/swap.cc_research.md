# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/swap.cc

## Purpose
Allocator-propagation test for `std::swap` on multimap.

## Important APIs/Data Structures
Uses `propagating_allocator` personalities and custom equality operators so the non-propagating unequal-allocator case becomes a defined scenario for observation.

## Control Flow
The first helper verifies that swap leaves allocator personalities attached to their original containers when propagation is disabled, while the second confirms that personalities move with the containers when propagation is enabled.

## Dependencies
System/library headers: <map>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
It completes the allocator-behavior cluster by covering the last major transfer operation after copy and move cases.

## Risks
The equal-comparing allocator trick is specific to the testsuite model and should not be mistaken for a normal user pattern.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
