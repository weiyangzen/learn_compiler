# Research: sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.ymwdlast/time.cal.ymwdlast.nonmembers/minus.pass.cpp

## Purpose
This libc++ conformance test validates `year_month_weekday_last` subtraction with `months` and `years` against the C++ chrono specification.

## Important APIs/Data Structures
Primary APIs/data structures are `year`, `month`, `weekday`, `weekday_last`, `year_month_weekday_last`, `years`, `months`, `October`, `Tuesday`, `std::chrono::months`, `std::chrono::years`. Local aliases/helpers are `year`, `month`, `weekday`, `weekday_last`, `year_month_weekday_last`, `years`, `months`.

## Control Flow
A `constexpr bool test()` runs representative arithmetic/assertion cases and is invoked both at runtime and through `static_assert(test())`.

## Dependencies
Direct includes are `<chrono>`, `<cassert>`, `<type_traits>`, `<utility>`, `"test_macros.h"`. Libc++ test support dependencies are `test_macros.h`.

## Integration Points
Integrated through the libc++ `std/time/time.cal` conformance tree; the test cross-checks calendar field access, validity, arithmetic, conversions to day-based time points, and formatting against other chrono calendar types.

## Risks
Calendar arithmetic is exposed to month/year rollover mistakes while preserving weekday/index or weekday-last state.

## Test/Build Signals
lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; expected result is successful compile and execution; 1 `static_assert` checks; 16 runtime/test-macro assertions; 84 source lines.
