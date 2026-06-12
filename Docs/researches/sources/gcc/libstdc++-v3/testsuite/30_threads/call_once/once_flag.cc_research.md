# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/call_once/once_flag.cc

## Purpose
This testcase exercises `std::call_once` and `std::once_flag`, usually around single-execution guarantees or regression fixes. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. One of the explicit compile-time checks is `std::is_default_constructible<std::once_flag>::value, ""`.

## Important APIs/Data Structures
Headers under test: `<mutex>`, `<testsuite_common_types.h>`. Key library types/specializations: `std::once_flag`. Testsuite meta-programming helpers from `testsuite_common_types.h` drive the same check across multiple built-in or user-defined types.

## Control Flow
The test is structured as helper routines such as `test01`, `test02`, and successful compilation of those routines is the main acceptance criterion. Compile-time gating is significant because `static_assert` enforces `std::is_default_constructible<std::once_flag>::value, ""`.

## Dependencies
Included headers: `<mutex>`, `<testsuite_common_types.h>`. DejaGNU directives: `dg-do compile { target c++11 }`. `testsuite_common_types.h` provides reusable typelists and predicate functors for sweeping the same operation across multiple integral types.

## Integration Points
The testcase plugs into libstdc++ threading coverage, so it exercises both library API semantics and the underlying target thread backend.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior.

## Test/Build Signals
Directive summary: `dg-do compile { target c++11 }`. Compile-time signal: 1 `static_assert` checks appear in the file. Build signal: success is determined without a standalone runtime entry point.
