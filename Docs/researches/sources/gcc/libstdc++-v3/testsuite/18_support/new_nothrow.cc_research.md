# Research: sources/gcc/libstdc++-v3/testsuite/18_support/new_nothrow.cc

## Purpose
PR libstdc++/68210 Exercises libstdc++ support facilities in a `run` libstdc++ testsuite case.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::bad_alloc`, `std::set_new_handler`.
- Local types used to shape the test: `MyBadAlloc`.
- Helper routines or named test entry points: `new_handler`, `delete`, `init`, `test01`, `test02`.

## Control Flow
- The file organizes its checks around `new_handler()`, `delete()`, `init()`, `test01()`, `test02()`.
- `main()` is the harness entry point and runs the helper checks in sequence.
- Runtime observations are enforced with `VERIFY`, which turns the first failed assumption into a test failure.

## Dependencies
- Direct includes: `new`, `stdlib.h`, `testsuite_hooks.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- Harness/build constraints: `dg-require-effective-target hosted`.
- The library surface under test is libstdc++ support facilities, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for libstdc++ support facilities.
- Integration with `testsuite_hooks.h` means behavior is surfaced through standard testsuite assertions rather than custom logging.

## Risks
- The primary risk is silent standards-conformance drift: a small library or compiler change could violate the encoded contract without affecting broader smoke tests.

## Test/Build Signals
- Primary harness action: `run`.
- Relevant DejaGNU directives: `dg-do run`, `dg-xfail-run-if "AIX operator new" { powerpc-ibm-aix*`, `dg-require-effective-target hosted`.
- Runtime success is signaled by all `VERIFY` checks holding and the process exiting normally.
