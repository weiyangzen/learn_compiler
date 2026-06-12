# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/incomplete_type.pass.cpp

## Purpose
Ensures `std::flat_map` and its iterator types can be instantiated as members of an incomplete key/mapped type.

## Important APIs/Data Structures
Defines `struct A` containing `using Map = std::flat_map<A, A>`, a nested map, `Map::iterator`, and `Map::const_iterator`; then defines `operator<` after the class is complete.

## Control Flow
Compilation of `A` exercises incomplete-type friendliness before comparison is fully defined. The runtime `test()` only default-constructs `A`, relying on successful instantiation as the core assertion.

## Dependencies
Depends on `<flat_map>`, `<vector>`, and `test_macros.h`.

## Integration Points
Integrates with container type completeness requirements and iterator facade instantiation for recursive data structures.

## Risks
A regression could require a complete `Key`/`T` too early, instantiate comparisons in member type declarations, or make iterators depend on complete value storage.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
