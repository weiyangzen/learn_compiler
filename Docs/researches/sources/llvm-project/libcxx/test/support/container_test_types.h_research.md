# Research: sources/llvm-project/libcxx/test/support/container_test_types.h

## Purpose
Supplies allocator-aware container test types for checking C++ container requirements around `CopyInsertable`, allocator construction, allocator rebinding, and construction argument forwarding.

## Important APIs/data structures
`detail::TypeID`, `TypeInfo`, and `makeArgumentID` create comparable identifiers for argument packs. `AllocatorConstructController` records expected allocator `construct` calls and whether construction is occurring inside allocator code. `ContainerTestAllocator<T, AllowConstructT>` asserts construction and destruction only target allowed types. `ExpectConstructGuard` scopes expected calls. `CopyInsertable<ID>` asserts it is constructed and destroyed under allocator control. Namespace `TCT` provides aliases for vector, deque, list, map, set, unordered map, and unordered set families using the test allocator.

## Control flow
Tests set expectations on the global controller. Allocator `construct` checks the forwarded argument type pack, marks allocator construction active, placement-news the object, and clears expectations when consumed. `CopyInsertable` copy constructors assert allocator context and prevent double-copying through `copied_once`.

## Dependencies
Requires C++11. Uses standard containers, allocators, hashing, placement new, and `test_macros.h`.

## Integration points
Used by container requirement tests to verify that containers call allocator traits correctly rather than constructing elements directly.

## Risks
The controller is global and not thread-safe. Missed `reset` calls can leak expectations across tests. `CopyInsertable` is deliberately fragile and asserts on unexpected construction routes.

## Test/build signals
Static allocator rebind assertions validate traits. Runtime assertions expose wrong allocator target type, wrong forwarded argument category, direct element construction, and unmatched expectations.
