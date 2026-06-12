# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/lexicographical_compare_three_way/constexpr.cc

## Purpose
Constant-evaluation coverage for lexicographical_compare_three_way, ensuring the selected overloads are accepted and behave correctly in `constexpr` or `static_assert` contexts.

## Important APIs/Data Structures
Algorithms under test: `lexicographical_compare_three_way`. Key local test functions: `test01()`, `test02()`, `test03()`.

## Control Flow
The file relies on compile-time instantiation rather than a runtime `main()` driver. `static_assert(...)` checks enforce constant-evaluation behavior at compile time. The algorithm executes during constant evaluation, so runtime-only code paths are excluded by construction.

## Dependencies
Standard headers: `<algorithm>`. DejaGnu directives constrain execution via `dg-do compile { target c++20 }`.

## Integration Points
Integrated as compile/link coverage, where overload resolution, template instantiation, and diagnostics are the primary observable outputs.

## Risks
Constant-evaluation coverage can miss runtime-only allocator, exception, or debug-iterator paths. Optimized bytewise comparison paths are sensitive to signedness and endianness.

## Test/Build Signals
Primary pass signal is successful compilation of the translation unit. `static_assert` adds compile-time behavioral validation.
