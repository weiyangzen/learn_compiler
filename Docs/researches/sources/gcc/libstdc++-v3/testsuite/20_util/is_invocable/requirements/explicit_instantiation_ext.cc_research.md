# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_invocable/requirements/explicit_instantiation_ext.cc

## Purpose
This compile-time C++11 test exercises `std::is_invocable` in a focused way, usually to lock down a corner case or previously reported regression rather than the full trait matrix.

## Important APIs/Data Structures
- Primary API: `std::is_invocable`.
- Local data structures and fixtures: `test_type`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
This is a compile-only translation unit with no meaningful runtime execution. Declarations and trait instantiations are enough to make the compiler either accept the intended case or emit the expected diagnostic.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++11.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_invocable` contract exposed from `<type_traits>`.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The file is mostly compile-time sampling. If the underlying trait fails in a shape not represented by these fixture types, this specific test will not notice it.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++11 } }`.
