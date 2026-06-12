# Research: sources/gcc/libstdc++-v3/testsuite/18_support/numeric_limits/specialization_default_values.cc

## Purpose
18.2.1.1 template class numeric_limits Exercises `std::numeric_limits` in a `unspecified` libstdc++ testsuite case. Expected warnings are part of the observable contract, not incidental output.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::numeric_limits`.
- Local types used to shape the test: `A`, `B`, `std`.
- Helper routines or named test entry points: `test01`, `test02`.

## Control Flow
- The file organizes its checks around `test01()`, `test02()`.
- `main()` is the harness entry point and runs the helper checks in sequence.
- Runtime observations are enforced with `VERIFY`, which turns the first failed assumption into a test failure.
- Diagnostic flow also matters because the test is preserving expected warning behavior.

## Dependencies
- Direct includes: `limits`, `limits.h`, `float.h`, `cwchar`, `testsuite_hooks.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- Harness/build constraints: `dg-add-options ieee`.
- The library surface under test is `std::numeric_limits`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `std::numeric_limits`.
- Integration with `testsuite_hooks.h` means behavior is surfaced through standard testsuite assertions rather than custom logging.

## Risks
- Warning-preservation tests are sensitive to GCC warning-policy changes, attribute handling, deprecation status, and nodiscard wording.
- Numeric trait expectations can shift with backend type model changes, feature macro gating, or target-specific constant definitions.

## Test/Build Signals
- Primary harness action: `unspecified`.
- Relevant DejaGNU directives: `dg-add-options ieee`, `dg-warning "has_denorm' is deprecated" "" { target c++23`, `dg-warning "has_denorm_loss' is deprecated" "" { target c++23`.
- Runtime success is signaled by all `VERIFY` checks holding and the process exiting normally.
- Expected-warning cases rely on `dg-warning` or `dg-bogus` markers as part of the contract.
