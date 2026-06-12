# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.string/format.string.std/escaped_output.pass.cpp

## Purpose
This runtime test validates properties of libc++'s Unicode escaped-output table for standard formatting. It protects table size assumptions and optimized handling of high Unicode ranges that require escaping.

## Important APIs/data structures
The file uses private `std::__escaped_output_table::__entries` and `std::__escaped_output_table::__needs_escape`. It encodes expected counts for Unicode General_Category groups Separator and Other, then subtracts a high-range exclusion optimized out of the table.

## Control flow
A constexpr `count_entries()` folds over table entries to count represented code points and compares the result with the expected total using `static_assert`. `main` then iterates selected Unicode ranges around the optimized boundary and asserts whether each code point needs escaping.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<format>`, `<functional>`, and `<numeric>`. The test is unsupported before C++23 and under a GCC always-inline issue configuration.

## Integration points
The file tests libc++ internals for `[format.string.escaped]` behavior. It is connected to generated or maintained Unicode property tables and the formatting implementation's debug escaped-output decisions.

## Risks
Unicode data updates are explicitly called out as likely to break this test because table counts and optimized ranges depend on category distribution. The source also contains comments documenting the high-range table omission assumptions that must be revalidated when data changes.

## Test/build signals
Passing signal is successful compile-time table count validation and runtime assertions over boundary ranges. Failures indicate stale Unicode category counts, incorrect `__needs_escape` behavior, or invalidated table compression assumptions.
