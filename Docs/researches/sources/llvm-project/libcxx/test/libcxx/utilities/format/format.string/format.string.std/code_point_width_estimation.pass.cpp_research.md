# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.string/format.string.std/code_point_width_estimation.pass.cpp

## Purpose
This runtime and constexpr test validates libc++'s Unicode code point width estimation table used by formatting. It checks hardcoded two-column ranges, invalid code point handling, and optimization boundary assumptions.

## Important APIs/data structures
The file includes the private header `<__format/width_estimation_table.h>` and calls `std::__width_estimation_table::__estimated_width`. It also inspects `std::__width_estimation_table::__entries` to validate table boundary assumptions.

## Control flow
Three constexpr-capable helpers check hardcoded width-2 ranges, invalid values that should have width 1, and before/after table optimization boundaries. `main` runs `test()` at runtime and also through `static_assert`.

## Dependencies
It includes `<cassert>`, `<format>`, `<functional>`, `<numeric>`, `test_macros.h`, and a private libc++ header with diagnostics temporarily suppressed. It is unsupported before C++20 and under a GCC always-inline issue configuration.

## Integration points
The test protects the internal Unicode width estimation table used by standard format string width calculations. It is tightly coupled to implementation optimizations that skip ranges before and after the stored table.

## Risks
Unicode data updates can legitimately change table contents and invalidate optimization assumptions. Because private table entries are asserted directly, table-generation or compression changes need coordinated test maintenance.

## Test/build signals
Passing signal is both runtime success and successful `static_assert(test())`. Failures identify incorrect width estimates or stale hardcoded boundary assumptions.
