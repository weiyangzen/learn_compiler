# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/inplace_merge/constexpr.cc

## Purpose
Constant-evaluation coverage for inplace_merge, is_sorted, ensuring the selected overloads are accepted and behave correctly in `constexpr` or `static_assert` contexts.

## Important APIs/Data Structures
Algorithms under test: `inplace_merge`, `is_sorted`. Ranges entry points: `std::ranges::inplace_merge`, `std::ranges::is_sorted`. Key local test functions: `create_array()`, `test01()`, `test02()`, `test03()`, `test04()`, `test05()`.

## Control Flow
The file relies on compile-time instantiation rather than a runtime `main()` driver. `static_assert(...)` checks enforce constant-evaluation behavior at compile time. The algorithm executes during constant evaluation, so runtime-only code paths are excluded by construction.

## Dependencies
Standard headers: `<algorithm>`, `<array>`, `<functional>`, `<utility>`. DejaGnu directives constrain execution via `dg-do compile { target c++26 }`.

## Integration Points
Integrated as compile/link coverage, where overload resolution, template instantiation, and diagnostics are the primary observable outputs. The source bridges classic algorithm semantics to the C++20 ranges front-end, including projections, sentinels, and constrained overload participation.

## Risks
Constant-evaluation coverage can miss runtime-only allocator, exception, or debug-iterator paths.

## Test/Build Signals
Primary pass signal is successful compilation of the translation unit. `static_assert` adds compile-time behavioral validation.
