# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_constant_evaluated/noexcept.cc

## Purpose
This compile-only check verifies the library declares `std::is_constant_evaluated()` as `noexcept`, which is part of the surface contract users rely on in constexpr-heavy code.

## Important APIs/Data Structures
- Primary APIs: `std::is_constant_evaluated`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
The entire test is a single namespace-scope `static_assert(noexcept(...))`. Compilation success proves the function declaration carries the correct exception specification.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++20.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_constant_evaluated` contract exposed from `<type_traits>`.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The file is mostly compile-time sampling. If the underlying trait fails in a shape not represented by these fixture types, this specific test will not notice it.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++20 } }`.
- Compile-time assertions: 1 `static_assert` check(s).
