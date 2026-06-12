# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.operations/lower_bound_transparent.pass.cpp

## Purpose
Tests heterogeneous `flat_map::lower_bound` overload participation and behavior when `Compare::is_transparent` is available.

## Important APIs/Data Structures
Important APIs are template lookup overloads accepting `Transparent<T>` or string literals. Each file defines a `Can*` concept that must accept `TransparentMap` and reject `NonTransparentMap`, and verifies the specified iterator/const_iterator return shape.

## Control Flow
The runtime test builds a string-key map using `TransparentComparator`, performs lower-bound offsets for exact and in-between string keys, and repeats const-map access where applicable. A final block toggles `transparent_used` to prove the comparator receives the heterogeneous argument, plus an LWG4239 `std::less<>` C-string scenario.

## Dependencies
Depends on `<flat_map>`, libc++ test macros, custom sequence containers such as `MinSequenceContainer`, allocator probes such as `min_allocator` or `test_allocator`, and flat-map helpers where transparent comparators or exception containers are needed. String-key tests use `<string>` and transparent helper types from `../helpers.h`.

## Integration Points
Exercises the public `std::flat_map` adaptor against libc++'s separated key/value storage model, iterator facade, comparator plumbing, and constexpr test matrix. These files exercise the heterogeneous lookup overload set shared by ordered flat associative containers.

## Risks
Risks include enabling overloads for non-transparent comparators, converting heterogeneous keys too early, returning the wrong constness, or computing insertion positions against pair values rather than keys.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
