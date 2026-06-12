# Research: sources/gcc/libstdc++-v3/testsuite/20_util/optional/range.cc

## Purpose
This file is a compile-time conformance or regression test for C++26 range support for `std::optional`. It exercises the relevant library surface entirely through type checks, `static_assert`s, feature-test macros, or overload selection, so the compiler and headers alone provide the observable result.

## Important APIs/Data Structures
The central API surface is `std::optional` together with the subfeature under test, such as `std::in_place`, `std::nullopt`, `std::make_optional`, observer members, monadic members, range members, relational operators, or reference-specialized `optional<T&>` support. Locally declared helper types drive the edge cases: `NonMovable`, `NonAssignable`. The file organizes checks through helpers such as `test_range_concepts`, `test_iterator_concepts`, `test_const_iterator_concepts`, `test_empty`, `test_non_empty`, `test`, `test_not_range`, `test_as_const`, and 3 more. Key headers shaping the testcase are `concepts`, `format`, `iterator`, `optional`, `ranges`, `string_view`, `vector`, `testsuite_hooks.h`.

## Control Flow
The file’s control flow is mostly declarative: declarations and `static_assert`s force overload resolution, trait evaluation, or macro checks during compilation. Harness control is encoded with directives such as `// { dg-do compile { target c++26 } }`.

## Dependencies
Direct header dependencies include `concepts`, `format`, `iterator`, `optional`, `ranges`, `string_view`, `vector`, `testsuite_hooks.h`. `testsuite_hooks.h` supplies the `VERIFY` macro used by runtime-oriented libstdc++ tests. This particular testcase also depends on C++26 ranges support and on optional’s new iterator/range surface being present in the configured standard mode.

## Integration Points
These checks integrate with the libstdc++ optional implementation by exercising the public `<optional>` header exactly as users would, making them sensitive to changes in constructors, concepts, comparison constraints, iterator exposure, feature macros, and the optional-reference extension. The range testcase also connects optional to `<ranges>`, `<iterator>`, and formatting constraints, so it guards cross-header interactions rather than only the core optional class template.

## Risks
The file is guarding against subtle ABI- and semantics-level regressions where type traits still compile but value category handling, aliasing, allocator propagation, or ordering/equality rules become observably wrong.

## Test/Build Signals
The primary signal is a clean compile under the requested standard mode, with compile-time checks such as `static_assert` succeeding (`static_assert` count: 47). Relevant harness directives include `// { dg-do compile { target c++26 } }`. This file is compile-only even though it contains `VERIFY` calls inside `constexpr` helpers; success depends on the optional range API being well-formed in template instantiations rather than on an executed binary.
