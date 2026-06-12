# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/noexcept.cc

## Purpose
Compile-time check of multimap move-assignment and swap `noexcept` properties under different comparator and allocator conditions.

## Important APIs/Data Structures
Builds three container aliases that vary allocator propagation and comparator swap behavior, then inspects `noexcept(v1 = std::move(v2))` and `noexcept(v1.swap(v2))`.

## Control Flow
Each helper contains only static assertions, so the file is purely about public exception specifications rather than executed behavior.

## Dependencies
System/library headers: <map>, <testsuite_allocator.h>.

## Integration Points
It complements the runtime allocator move/swap tests by pinning down the contract generic code sees at compile time.

## Risks
One case depends on a GNU extension for `std::allocator`, so the file should be interpreted as a libstdc++ contract test rather than a fully portable standard-library expectation.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++11 } }
