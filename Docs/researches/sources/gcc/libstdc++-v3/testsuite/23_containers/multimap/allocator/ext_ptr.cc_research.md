# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/multimap/allocator/ext_ptr.cc

## Purpose
Compatibility test for multimap with allocators that use custom pointer types.

## Important APIs/Data Structures
Explicitly instantiates `std::multimap` with `CustomPointerAlloc` and then performs a minimal insert-and-iterate runtime check.

## Control Flow
After the namespace-scope explicit instantiation catches template-formation problems, `test01` inserts one element and verifies that incrementing `begin()` reaches `end()`.

## Dependencies
System/library headers: <map>, <memory>, <testsuite_hooks.h>, <testsuite_allocator.h>.

## Integration Points
This protects allocator-traits integration in the tree implementation, which can regress separately from ordinary raw-pointer allocator support.

## Risks
Runtime coverage is intentionally minimal and mostly proves instantiation plus basic node linkage rather than a full custom-pointer behavioral matrix.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++11 } }
