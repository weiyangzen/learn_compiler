# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.modifiers/insert_transparent.pass.cpp

## Purpose
Checks heterogeneous/transparent insert overloads for `flat_map`, including the hinted form, while confirming the map must eagerly form `value_type` rather than compare pair-like objects transparently.

## Important APIs/Data Structures
Covers `insert(P&&)` and `insert(const_iterator, P&&)`, a `CanInsert` concept, `TransparentComparator`, `ConvertibleTransparent`, tuple-like construction into `pair<key_type, mapped_type>`, and ambiguity checks against range insertion.

## Control Flow
The test inserts convertible-transparent pair/tuple values into maps with a transparent comparator, verifies returned iterator/bool types, checks that `transparent_used` remains false for value insertion, tests overload ambiguity using an `Evil` type convertible to both value and iterator, then runs shared emplace exception cases and an LWG4239 string-literal scenario.

## Dependencies
Depends on `<flat_map>`, libc++ test macros, custom sequence containers such as `MinSequenceContainer`, allocator probes such as `min_allocator` or `test_allocator`, and flat-map helpers where transparent comparators or exception containers are needed. It also uses `<tuple>`, `<compare>`, concepts, and the shared transparent comparator helpers from the sibling helpers header.

## Integration Points
Exercises the public `std::flat_map` adaptor against libc++'s separated key/value storage model, iterator facade, comparator plumbing, and constexpr test matrix. This is a direct guard for the overload set added around heterogeneous flat associative insertion.

## Risks
The highest risk is overload ambiguity between value insertion and iterator-range insertion. Another risk is accidentally invoking transparent comparison before `value_type` construction, which would diverge from the intended flat_map behavior.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
