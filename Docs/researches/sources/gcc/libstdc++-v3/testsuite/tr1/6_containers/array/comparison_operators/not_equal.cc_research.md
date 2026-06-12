# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/array/comparison_operators/not_equal.cc

## Purpose
Exercises inequality comparison for identical and different arrays.

## Important APIs/Data Structures
`operator!=` on `std::tr1::array<int, 5>`.

## Control Flow
A single `test01()` builds a baseline array, an equal array, and an ordered/different array, then evaluates the relevant relational operator with `VERIFY`. `main()` only calls the helper.

## Dependencies
Dependencies are `<tr1/array>`, `<testsuite_hooks.h>`. Runtime cases also depend on `VERIFY` from `<testsuite_hooks.h>`.

## Integration Points
This test lives in the TR1 container conformance area and focuses on one narrow contract at a time so that failures localize cleanly to a specific member, operator, or synopsis declaration.

## Risks
Coverage is intentionally narrow and example-driven. These checks are excellent at catching interface regressions but do not explore allocator behavior, constexpr behavior, ABI layout, or exhaustive iterator misuse.

## Test/Build Signals
DejaGnu directives are `No explicit DejaGnu directives in the file body.`. Files with `dg-do compile` are pure compile checks; the others expect a clean runtime pass with all `VERIFY` assertions satisfied.
