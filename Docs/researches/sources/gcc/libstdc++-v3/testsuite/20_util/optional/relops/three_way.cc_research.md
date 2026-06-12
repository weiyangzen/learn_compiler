# Research: sources/gcc/libstdc++-v3/testsuite/20_util/optional/relops/three_way.cc

## Purpose
This file is a compile-time conformance or regression test for C++20 three-way comparison for optionals. It exercises the relevant library surface entirely through type checks, `static_assert`s, feature-test macros, or overload selection, so the compiler and headers alone provide the observable result.

## Important APIs/Data Structures
The central API surface is `std::optional` together with the subfeature under test, such as `std::in_place`, `std::nullopt`, `std::make_optional`, observer members, monadic members, range members, relational operators, or reference-specialized `optional<T&>` support. Locally declared helper types drive the edge cases: `E`, `U`. The file organizes checks through helpers such as `test01`, `test02`, `test03`. Key headers shaping the testcase are `optional`.

## Control Flow
The file’s control flow is mostly declarative: declarations and `static_assert`s force overload resolution, trait evaluation, or macro checks during compilation. Harness control is encoded with directives such as `// { dg-do compile { target c++20 } }`.

## Dependencies
Direct header dependencies include `optional`.

## Integration Points
These checks integrate with the libstdc++ optional implementation by exercising the public `<optional>` header exactly as users would, making them sensitive to changes in constructors, concepts, comparison constraints, iterator exposure, feature macros, and the optional-reference extension.

## Risks
The file is guarding against subtle ABI- and semantics-level regressions where type traits still compile but value category handling, aliasing, allocator propagation, or ordering/equality rules become observably wrong.

## Test/Build Signals
The primary signal is a clean compile under the requested standard mode, with compile-time checks such as `static_assert` succeeding (`static_assert` count: 37). Relevant harness directives include `// { dg-do compile { target c++20 } }`.
