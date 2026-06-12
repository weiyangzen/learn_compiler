# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic/requirements/compare_exchange_lowering.cc

## Purpose
This testcase targets the primary `std::atomic` API surface or one of its specialization-sensitive requirements. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values.

## Important APIs/Data Structures
Headers under test: `<atomic>`, `<testsuite_common_types.h>`. Key library types/specializations: `std::atomic<e>`, `std::atomic<void*>`. Notable APIs exercised: `compare_exchange_weak`, `compare_exchange_strong`. Testsuite meta-programming helpers from `testsuite_common_types.h` drive the same check across multiple built-in or user-defined types.

## Control Flow
The test is structured as helper routines such as `test01`, and successful compilation of those routines is the main acceptance criterion.

## Dependencies
Included headers: `<atomic>`, `<testsuite_common_types.h>`. DejaGNU directives: `dg-do compile { target c++11 }`. `testsuite_common_types.h` provides reusable typelists and predicate functors for sweeping the same operation across multiple integral types.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior.

## Test/Build Signals
Directive summary: `dg-do compile { target c++11 }`. Build signal: success is determined without a standalone runtime entry point.
