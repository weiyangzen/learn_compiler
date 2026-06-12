# Research: sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.ymwdlast/time.cal.ymwdlast.nonmembers/comparisons.pass.cpp

## Purpose
This libc++ conformance test validates `year_month_weekday_last` equality and inequality operators against the C++ chrono specification.

## Important APIs/Data Structures
Primary APIs/data structures are `year`, `month`, `weekday`, `weekday_last`, `year_month_weekday_last`, `January`, `February`, `Tuesday`, `Wednesday`, `operator==`, `operator!=`. Local aliases/helpers are `year`, `month`, `weekday`, `weekday_last`, `year_month_weekday_last`.

## Control Flow
The test combines compile-time assertions for constexpr/noexcept/type properties with runtime loops or cases that cover values not convenient for `static_assert`.

## Dependencies
Direct includes are `<chrono>`, `<type_traits>`, `<cassert>`, `"test_macros.h"`, `"test_comparisons.h"`. Libc++ test support dependencies are `test_macros.h`, `test_comparisons.h`.

## Integration Points
Integrated through the libc++ `std/time/time.cal` conformance tree; the test cross-checks calendar field access, validity, arithmetic, conversions to day-based time points, and formatting against other chrono calendar types.

## Risks
Validity and comparison regressions can silently accept impossible calendar combinations or compare only part of the stored year/month/weekday state.

## Test/Build Signals
lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; expected result is successful compile and execution; 8 `static_assert` checks; 3 runtime/test-macro assertions; 115 source lines.
