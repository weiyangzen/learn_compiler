# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_implicit_lifetime/version.cc

## Purpose
This compile-only C++23 test checks that `<version>` advertises `__cpp_lib_is_implicit_lifetime` and that the macro value is at least `202302L`, which is the library feature signal expected by users and build systems.

## Important APIs/Data Structures
- Primary API: `std::is_implicit_lifetime`.
- Supporting headers: Exposes feature-test macros so the library advertises the trait in `<version>` as required by the standard.

## Control Flow
There is no function body. Preprocessor checks fire immediately after including `<version>`, so compilation only succeeds when the feature-test macro exists and carries the required value.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++23.
- Direct headers: `version`.
- Extra harness constraints: `// { dg-add-options no_pch }`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_implicit_lifetime` contract exposed from `<type_traits>`.
- Harness integration point: extra compile options are part of the behavior being tested, not incidental build noise.

## Risks
- The file is mostly compile-time sampling. If the underlying trait fails in a shape not represented by these fixture types, this specific test will not notice it.
- Feature-test macro checks can fail because of header-export mistakes even when the trait implementation itself works, so green status depends on both semantics and macro plumbing.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++23 } }`.
- Additional harness notes: `// { dg-add-options no_pch }`.
