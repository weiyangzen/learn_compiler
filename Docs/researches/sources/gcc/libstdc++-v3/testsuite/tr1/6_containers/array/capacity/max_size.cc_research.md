# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/array/capacity/max_size.cc

## Purpose
Checks `std::tr1::array::max_size()` against the template extent, including `N == 0`.

## Important APIs/Data Structures
`std::tr1::array<int, N>` and `VERIFY`.

## Control Flow
A single `test01()` creates one non-zero-length array case and one zero-length array case, applies the queried capacity member, and verifies the expected boolean or size result. `main()` just dispatches to that helper.

## Dependencies
Dependencies are `<tr1/array>`, `<testsuite_hooks.h>`. Runtime cases also depend on `VERIFY` from `<testsuite_hooks.h>`.

## Integration Points
This test lives in the TR1 container conformance area and focuses on one narrow contract at a time so that failures localize cleanly to a specific member, operator, or synopsis declaration.

## Risks
Coverage is intentionally narrow and example-driven. These checks are excellent at catching interface regressions but do not explore allocator behavior, constexpr behavior, ABI layout, or exhaustive iterator misuse.

## Test/Build Signals
DejaGnu directives are `No explicit DejaGnu directives in the file body.`. Files with `dg-do compile` are pure compile checks; the others expect a clean runtime pass with all `VERIFY` assertions satisfied.
