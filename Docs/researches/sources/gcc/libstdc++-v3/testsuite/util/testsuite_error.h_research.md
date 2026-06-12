# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_error.h

## Purpose
Provides simple custom `std::error_category` subclasses for tests covering `std::error_code`, inheritance, and category identity behavior.

## Important APIs/data structures
- `__gnu_test::test_category`: derives from `std::error_category`, overrides `name()` and `message(int)`.
- `__gnu_test::test_derived_category`: derives from `test_category` and overrides `name()` only.

## Control flow
- `name()` returns fixed string literals identifying each category type.
- `message(int)` always returns placeholder text, making it suitable for tests that care about dispatch and category polymorphism rather than real error strings.

## Dependencies
- `<string>`, `<system_error>`, and `<testsuite_hooks.h>`.

## Integration points
- Included by error-system tests that need stable, local category implementations.
- The derived category helps verify virtual dispatch through base references or pointers.

## Risks
- Minimal implementation means tests must not assume meaningful error messages.
- Since the file only defines categories, stateful or singleton usage patterns must be supplied by individual tests.

## Test/build signals
- Header-only and trivial to compile.
- Presence of inheritance indicates tests likely validate category RTTI/virtual behavior in addition to `error_code` comparisons.
