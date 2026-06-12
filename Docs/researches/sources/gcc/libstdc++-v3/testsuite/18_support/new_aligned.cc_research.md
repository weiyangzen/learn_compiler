# Research: sources/gcc/libstdc++-v3/testsuite/18_support/new_aligned.cc

## Purpose
Exercises libstdc++ support facilities in a `run (target c++17` libstdc++ testsuite case.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::align_val_t`.
- Local types used to shape the test: `Test`.
- Helper routines or named test entry points: `test01`.

## Control Flow
- The file organizes its checks around `test01()`.
- `main()` is the harness entry point and runs the helper checks in sequence.
- Runtime observations are enforced with `VERIFY`, which turns the first failed assumption into a test failure.

## Dependencies
- Direct includes: `new`, `memory`, `testsuite_hooks.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- The library surface under test is libstdc++ support facilities, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for libstdc++ support facilities.
- Integration with `testsuite_hooks.h` means behavior is surfaced through standard testsuite assertions rather than custom logging.

## Risks
- The primary risk is silent standards-conformance drift: a small library or compiler change could violate the encoded contract without affecting broader smoke tests.

## Test/Build Signals
- Primary harness action: `run (target c++17`.
- Relevant DejaGNU directives: `dg-do run { target c++17`.
- Runtime success is signaled by all `VERIFY` checks holding and the process exiting normally.
