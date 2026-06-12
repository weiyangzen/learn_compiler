# Research: sources/gcc/libstdc++-v3/testsuite/18_support/numeric_limits/is_iec559.cc

## Purpose
18.2.1.1 template class numeric_limits Exercises `std::numeric_limits` in a `unspecified` libstdc++ testsuite case.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::numeric_limits`.
- Helper routines or named test entry points: `test_is_iec559`, `test04`.

## Control Flow
- The file organizes its checks around `test_is_iec559()`, `test04()`.
- `main()` is the harness entry point and runs the helper checks in sequence.
- Runtime observations are enforced with `VERIFY`, which turns the first failed assumption into a test failure.

## Dependencies
- Direct includes: `limits`, `limits.h`, `float.h`, `cwchar`, `testsuite_hooks.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- Harness/build constraints: `dg-add-options ieee`.
- The library surface under test is `std::numeric_limits`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `std::numeric_limits`.
- Integration with `testsuite_hooks.h` means behavior is surfaced through standard testsuite assertions rather than custom logging.

## Risks
- Numeric trait expectations can shift with backend type model changes, feature macro gating, or target-specific constant definitions.

## Test/Build Signals
- Primary harness action: `unspecified`.
- Relevant DejaGNU directives: `dg-add-options ieee`.
- Runtime success is signaled by all `VERIFY` checks holding and the process exiting normally.
