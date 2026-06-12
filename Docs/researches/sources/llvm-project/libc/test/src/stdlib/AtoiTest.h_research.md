# Research: sources/llvm-project/libc/test/src/stdlib/AtoiTest.h

## Purpose
This header provides a reusable typed test fixture and macro for testing atoi-family functions. It is intended to generate consistent tests for functions that convert decimal strings to integer return types.

## Important APIs/data structures
`template <typename ReturnT> struct AtoTest` derives from `LIBC_NAMESPACE::testing::Test`. It defines `FunctionT = ReturnT (*)(const char *)` and helper methods `validNumbers`, `nonBaseTenWholeNumbers`, and `notNumbers`. The `ATOI_TEST(name, func)` macro creates a typed fixture alias and three `TEST_F` cases.

## Control flow
Each helper accepts a conversion function pointer and runs a sequence of assertions. `validNumbers` checks signs, leading whitespace, trailing text, int limits, and optionally long-long limits for wider return types. A constexpr branch handles chosen overflow casting behavior for `int` returns when `long` is wider. `nonBaseTenWholeNumbers` verifies that atoi-style parsing remains base-10 and stops at decimal points. `notNumbers` checks nonnumeric strings return zero.

## Dependencies
The header depends on LLVM libc numeric limits, type traits for `is_same_v`, and the unit test framework. It expects callers to include the concrete atoi-family function under test before invoking `ATOI_TEST`.

## Integration points
This header centralizes behavior expectations for `atoi`, `atol`, `atoll`, or similar functions. It lets each concrete test file bind a libc function while reusing the same semantic matrix.

## Risks
The macro emits test names and fixture aliases, so duplicate `name` arguments in one translation unit would conflict. Some overflow cases are explicitly described as undefined by the C standard but chosen for compatibility and fuzzing consistency, so they are implementation-policy tests rather than portable requirements.

## Test/build signals
The header itself emits no tests until `ATOI_TEST` is invoked. When used, it generates `ValidNumbers`, `NonBaseTenWholeNumbers`, and `NotNumbers` tests for the chosen conversion function.
