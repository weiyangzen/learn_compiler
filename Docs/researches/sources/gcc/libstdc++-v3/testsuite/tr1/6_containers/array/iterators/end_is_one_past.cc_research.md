# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/array/iterators/end_is_one_past.cc

## Purpose
Confirms that `end()` is one-past-the-last element rather than the final element itself.

## Important APIs/Data Structures
`begin()`, `end()`, random-access iterator arithmetic.

## Control Flow
A single `test01()` constructs the array, captures `begin()` and `end()`, and verifies that `end()` is not equal to the iterator pointing at the last element. `main()` only dispatches to the helper.

## Dependencies
Dependencies are `<tr1/array>`, `<stdexcept>`, `<testsuite_hooks.h>`. Runtime cases also depend on `VERIFY` from `<testsuite_hooks.h>`.

## Integration Points
This test lives in the TR1 container conformance area and focuses on one narrow contract at a time so that failures localize cleanly to a specific member, operator, or synopsis declaration.

## Risks
Coverage is intentionally narrow and example-driven. These checks are excellent at catching interface regressions but do not explore allocator behavior, constexpr behavior, ABI layout, or exhaustive iterator misuse.

## Test/Build Signals
DejaGnu directives are `No explicit DejaGnu directives in the file body.`. Files with `dg-do compile` are pure compile checks; the others expect a clean runtime pass with all `VERIFY` assertions satisfied.
