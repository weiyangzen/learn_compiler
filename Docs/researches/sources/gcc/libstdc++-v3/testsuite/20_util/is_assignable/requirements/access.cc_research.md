# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_assignable/requirements/access.cc

## Purpose
This access-control regression ensures `std::is_assignable` is evaluated in an unrelated context, not with friend-only privileges. The direct assignment inside the friend is valid, but the trait must still report `false` because the conversion operator is not generally accessible.

## Important APIs/Data Structures
- Primary APIs: `std::is_assignable`, `std::is_assignable_v`.
- Local data structures and fixtures: `S`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
Friend function `g()` first performs a direct assignment that is intentionally allowed in friend context. It then asks `std::is_assignable` about the same operation and expects `false`, proving the trait is evaluated as if from an unrelated context.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++11.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_assignable` contract exposed from `<type_traits>`.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The file is mostly compile-time sampling. If the underlying trait fails in a shape not represented by these fixture types, this specific test will not notice it.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++11 } }`.
- Compile-time assertions: 2 `static_assert` check(s).
