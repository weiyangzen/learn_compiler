# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/array/element_access/at_out_of_range.cc

## Purpose
Checks that `at()` throws `std::out_of_range` at the first invalid index.

## Important APIs/Data Structures
`array::at`, `std::out_of_range`, and `VERIFY`.

## Control Flow
A single `test01()` constructs an array, calls `a.at(len)` inside a `try` block, and uses the catch structure to distinguish the expected `std::out_of_range` from any other outcome. `main()` dispatches the helper.

## Dependencies
Dependencies are `<tr1/array>`, `<stdexcept>`, `<testsuite_hooks.h>`. Runtime cases also depend on `VERIFY` from `<testsuite_hooks.h>`.

## Integration Points
This test lives in the TR1 container conformance area and focuses on one narrow contract at a time so that failures localize cleanly to a specific member, operator, or synopsis declaration.

## Risks
Coverage is intentionally narrow and example-driven. These checks are excellent at catching interface regressions but do not explore allocator behavior, constexpr behavior, ABI layout, or exhaustive iterator misuse.

## Test/Build Signals
DejaGnu directives are `No explicit DejaGnu directives in the file body.`. Files with `dg-do compile` are pure compile checks; the others expect a clean runtime pass with all `VERIFY` assertions satisfied.
