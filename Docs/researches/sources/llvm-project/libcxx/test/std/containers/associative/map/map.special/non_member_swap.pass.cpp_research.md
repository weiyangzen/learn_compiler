# Research: sources/llvm-project/libcxx/test/std/containers/associative/map/map.special/non_member_swap.pass.cpp

## Purpose
This runtime libc++ conformance test verifies `std::map` non-member `swap` behavior using concrete ordered container instances and assertions over returned iterators, values, sizes, allocator state, or comparison results.

## Important APIs/data structures
The file quotes or exercises standard signatures such as `template <class Key, class T, class Compare, class Allocator>`; `swap(map<Key, T, Compare, Allocator>& x, map<Key, T, Compare, Allocator>& y);`. The main data shape is `std::pair<const Key, T>` stored with unique ordered keys.

## Control flow
`main` builds representative `std::map` objects, performs the tested operation, and validates postconditions with 34 runtime assertions plus 0 static-style checks where present. Blocks cover mutable and const containers, allocator/comparator variants, duplicate-key cases for multimaps, and standard-version-specific branches when guarded by feature macros.

## Dependencies
Direct dependencies are `<map>`, `<cassert>`, `"test_macros.h"`, `"test_allocator.h"`, `"../../../test_compare.h"`, `"min_allocator.h"`. Source-level helper coverage includes minimal allocator coverage, iterator/debug iterator coverage, exception-safety coverage.

## Integration points
The file integrates with the libc++ lit test suite under `map.special` and exercises the public `<map>` container contract rather than implementation internals. It validates non-member customization points and comparison/swap behavior visible to generic code.

## Risks
Key risks: observer/type/concept regressions can break generic code even when simple runtime behavior still appears correct.

## Test/build signals
Build/test signals are successful libc++ test execution with all `assert` checks satisfied; version-gated branches compiling only for the intended `TEST_STD_VER` ranges; allocator variants preserving values and reported allocator state.
