# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_convertible/requirements/access.cc

## Purpose
This access-control regression for PR c++/107049 verifies that `std::is_convertible` does not incorrectly treat a private conversion operator as usable simply because the operator body can mention the trait. The enclosing translation unit must still see the conversion as inaccessible.

## Important APIs/Data Structures
- Primary APIs: `std::is_convertible`, `std::is_convertible_v`.
- Local data structures and fixtures: `Private`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
The private conversion operator contains a nested `static_assert`, and the file repeats the same assertion at namespace scope. Both assertions must agree that the conversion is not generally accessible, so compilation fails if access checking leaks private privileges into the trait.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++11.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_convertible` contract exposed from `<type_traits>`.
- Historical integration point: PR c++/107049.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The file is mostly compile-time sampling. If the underlying trait fails in a shape not represented by these fixture types, this specific test will not notice it.
- Feature-test macro checks can fail because of header-export mistakes even when the trait implementation itself works, so green status depends on both semantics and macro plumbing.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target  c++11 } }`.
- Compile-time assertions: 3 `static_assert` check(s).
