# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/replace_copy_if/constrained.cc

## Purpose
C++20 ranges coverage for `replace_copy_if`. The test exercises iterator/sentinel and range overloads, projection support, and the concrete result objects returned by the constrained algorithm APIs.

## Important APIs/Data Structures
The important APIs are `std::ranges` algorithm overloads plus their returned result types, usually destructured as `auto [in, out]` for copy-style algorithms or checked as a single iterator/subrange for in-place algorithms. The file-local structs (`X`, `Y`) and projections like `&X::i` or `&Y::i` are substantive because they verify projection-aware comparisons and replacement/removal semantics across multiple fields.

## Control Flow
The file is organized as a sequence of focused blocks or helper tests. Each block prepares arrays or test ranges, calls a `std::ranges` overload, checks the returned iterator/result object, and then validates the mutated or copied range with `ranges::equal`; a final `static_assert` usually covers the constexpr-friendly branch.

## Dependencies
Direct includes are <algorithm>, <testsuite_hooks.h>, <testsuite_iterators.h>. The source also depends on the GCC testsuite harness named by those headers, such as `testsuite_hooks.h` for `VERIFY`, `testsuite_iterators.h` for iterator wrappers, `testsuite_api.h`/`testsuite_character.h` for explicit-instantiation types, or `testsuite_rvalref.h` for move-focused fixtures.

## Integration Points
The file integrates through the standard GCC testsuite harness and its dg directives (`dg-do run {target c++20`). Runtime tests report through `VERIFY`, while compile-only cases rely on successful translation or `static_assert`/`#error` behavior.

## Risks
Ranges coverage is good for projections and result objects, but the scenarios are still hand-picked. Borrowed-range subtleties, exotic sentinels, and pathological predicate side effects are not explored deeply.

## Test/Build Signals
dg directives: `dg-do run {target c++20`. Assertion style: `8` `VERIFY` checks from `testsuite_hooks.h`. Compile-time signal: `1` `static_assert` gate(s).
