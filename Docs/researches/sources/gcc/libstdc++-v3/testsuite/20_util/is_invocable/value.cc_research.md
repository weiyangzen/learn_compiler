# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_invocable/value.cc

## Purpose
This compile-time C++17 trait matrix validates `std::is_invocable`. The file is the main semantic coverage point for this trait family and uses `static_assert`-based positive and negative cases rather than runtime logic.

## Important APIs/Data Structures
- Primary APIs: `std::is_invocable_v`, `std::is_invocable`, `std::is_invocable_r_v`, `std::is_invocable_r`.
- Local data structures and fixtures: `X`, `F`.
- Supporting headers: the file stays intentionally small and relies mostly on `<type_traits>` plus DejaGNU directives.

## Control Flow
The main control path lives in `is_invocable()`, `is_invocable_r()`, `test01()`. Those functions do not perform meaningful runtime work; they exist to group `static_assert` checks so that successful compilation is the test oracle.

## Dependencies
- Harness mode: DejaGNU runs this file as a `compile` test in C++17.
- Direct headers: `type_traits`.
- Extra harness constraints: none beyond the language-level gate encoded by `dg-do`.

## Integration Points
- The file is part of the libstdc++ `20_util` testsuite and directly validates the `std::is_invocable` contract exposed from `<type_traits>`.
- Harness integration point: the test is self-checking through successful instantiation or `static_assert` evaluation with no external input files.

## Risks
- The matrix is broad but still example-driven; unusual user-defined conversions or compiler builtin changes can regress uncovered cases while the sampled assertions continue to pass.

## Test/Build Signals
- Primary signal: `// { dg-do compile { target c++17 } }`.
- Compile-time assertions: 103 `static_assert` check(s).
