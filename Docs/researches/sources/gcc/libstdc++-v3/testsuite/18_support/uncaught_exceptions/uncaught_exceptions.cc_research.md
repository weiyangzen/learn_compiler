# Research: sources/gcc/libstdc++-v3/testsuite/18_support/uncaught_exceptions/uncaught_exceptions.cc

## Purpose
Exercises libstdc++ support facilities in a `run (target c++17` libstdc++ testsuite case.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::uncaught_exceptions`.
- Local types used to shape the test: `UncaughtVerifier`, `Transaction`, `Wrap`.
- Helper routines or named test entry points: `test01`, `test02`, `test03`, `test04`, `test05`, `test06`, `test07`.

## Control Flow
- The file organizes its checks around `test01()`, `test02()`, `test03()`, `test04()`, `test05()`, `test06()`, `test07()`.
- `main()` is the harness entry point and runs the helper checks in sequence.
- Exception control flow is central: the test throws, catches, and inspects values to confirm propagation and type preservation.
- Runtime observations are enforced with `VERIFY`, which turns the first failed assumption into a test failure.

## Dependencies
- Direct includes: `cassert`, `exception`, `testsuite_hooks.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- Harness/build constraints: `dg-add-options no_pch`.
- The library surface under test is libstdc++ support facilities, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for libstdc++ support facilities.
- Integration with `testsuite_hooks.h` means behavior is surfaced through standard testsuite assertions rather than custom logging.

## Risks
- The primary risk is silent standards-conformance drift: a small library or compiler change could violate the encoded contract without affecting broader smoke tests.

## Test/Build Signals
- Primary harness action: `run (target c++17`.
- Relevant DejaGNU directives: `dg-do run { target c++17`, `dg-add-options no_pch`.
- Runtime success is signaled by all `VERIFY` checks holding and the process exiting normally.
- Feature-test macros are part of the build signal, so these files double as availability gates for newer standard-library features.
