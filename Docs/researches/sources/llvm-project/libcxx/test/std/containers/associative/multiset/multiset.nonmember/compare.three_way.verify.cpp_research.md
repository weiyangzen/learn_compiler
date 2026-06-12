# Research: sources/llvm-project/libcxx/test/std/containers/associative/multiset/multiset.nonmember/compare.three_way.verify.cpp

## Purpose

This verify diagnostic test covers `operator<=> diagnostics` for `std::multiset`. It focuses on invalid three-way comparison instantiations, using the local libc++ test harness to pin down standard conformance for this associative-container surface.

## Important APIs and Data Structures

Key APIs and structures are `std::multiset`, `operator<=> diagnostics`, the container `value_type`/iterator aliases exercised in the test, and any local helper types pulled in by the includes. Source synopsis/directives captured from the file: UNSUPPORTED: c++03, c++11, c++14, c++17; <set>; class set; template<class Key, class Compare, class Allocator>; synth-three-way-result<Key> operator<=>(const set<Key, Compare, Allocator>& x,.

## Control Flow

The verify test compiles under the diagnostic harness and checks annotated diagnostics for `operator<=> diagnostics`. It has no runtime control path; success means the compiler emits the intended errors or warnings at the marked source locations. The file contains 8 expected diagnostic marker(s).

## Dependencies

The test depends on <set>, "test_allocator.h". Local helper usage noted from the file: test allocator state/propagation coverage, expected diagnostic annotations.

## Integration Points

This file integrates with libc++ lit tests under `test/std/containers/associative` and guards the public `<set>` or `<map>` container contract rather than implementation internals. It is relevant to changes in associative tree lookup, insertion/erasure, node handles, comparator handling, allocator handling, concept declarations, and C++ standard-version feature gates touched by `operator<=> diagnostics`.

## Risks

type traits and constraints can silently drift when implementation signatures change duplicate-key equivalence ranges must be preserved, not collapsed to unique-key behavior

## Test/Build Signals

Build signal is the verify harness matching 8 expected diagnostic marker(s). Standard gates: UNSUPPORTED: c++03, c++11, c++14, c++17.
