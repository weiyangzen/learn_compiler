# Research: sources/llvm-project/libcxx/test/std/time/time.cal/time.cal.ymwdlast/time.cal.ymwdlast.members/op_sys_days.pass.cpp

## Purpose
This libc++ conformance test validates conversion from `year_month_weekday_last` to `sys_days` against the C++ chrono specification.

## Important APIs/Data Structures
Primary APIs/data structures are `year`, `month`, `year_month_weekday_last`, `sys_days`, `days`, `weekday`, `weekday_last`, `January`, `Tuesday`, `November`. Local aliases/helpers are `year`, `month`, `year_month_weekday_last`, `sys_days`, `days`, `weekday`, `weekday_last`.

## Control Flow
The test combines compile-time assertions for constexpr/noexcept/type properties with runtime loops or cases that cover values not convenient for `static_assert`.

## Dependencies
Direct includes are `<chrono>`, `<cassert>`, `<type_traits>`, `<utility>`, `"test_macros.h"`. Libc++ test support dependencies are `test_macros.h`.

## Integration Points
Integrated through the libc++ `std/time/time.cal` conformance tree; the test cross-checks calendar field access, validity, arithmetic, conversions to day-based time points, and formatting against other chrono calendar types.

## Risks
Calendar conversion regressions usually show up as wrong weekday index selection, failed round trips through `sys_days`/`local_days`, or mishandling index zero and fifth-weekday cases.

## Test/Build Signals
lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`; expected result is successful compile and execution; 3 `static_assert` checks; 3 runtime/test-macro assertions; 70 source lines.
