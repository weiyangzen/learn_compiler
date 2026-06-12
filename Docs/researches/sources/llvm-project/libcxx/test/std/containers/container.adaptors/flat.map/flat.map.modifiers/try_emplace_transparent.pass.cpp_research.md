# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/try_emplace_transparent.pass.cpp

## Purpose
Tests heterogeneous `try_emplace` overloads enabled by transparent comparators, including hinted insertion, overload constraints, actual transparent-comparator dispatch, and string-literal lookup/insertion from LWG4239.

## Important APIs/Data Structures
Important APIs are `try_emplace(K&&, Args&&...)` and `try_emplace(const_iterator, K&&, Args&&...)`. The file uses `TransparentComparator`, `ConvertibleTransparent`, `NonConvertibleTransparent`, iterator-type negative checks, and `Emplaceable`/`Moveable` constructor probes.

## Control Flow
Static assertions verify that only transparent maps with constructible keys/mapped values accept the overloads and that iterator-like first arguments do not bind to the heterogeneous key overload. Runtime cases insert and skip keys via `ConvertibleTransparent`, assert moves only happen on insertion, prove `transparent_used` flips for lookup, test string literals, and run exception tests.

## Dependencies
Depends on `<flat_map>`, libc++ test macros, custom sequence containers such as `MinSequenceContainer`, allocator probes such as `min_allocator` or `test_allocator`, and flat-map helpers where transparent comparators or exception containers are needed. The test is also marked unsupported on GCC because GCC 15 ICEs on it.

## Integration Points
Exercises the public `std::flat_map` adaptor against libc++'s separated key/value storage model, iterator facade, comparator plumbing, and constexpr test matrix. This file anchors transparent flat_map insertion to the comparator and overload-resolution machinery.

## Risks
Risks include accidental participation for non-transparent comparators, ambiguity with hinted overloads, eager key conversion that bypasses transparent comparison, or compiler-specific template instantiation failures.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`. It is additionally `UNSUPPORTED: gcc`.
