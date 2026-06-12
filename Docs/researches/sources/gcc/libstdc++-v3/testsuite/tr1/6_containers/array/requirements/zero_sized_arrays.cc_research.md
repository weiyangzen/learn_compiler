# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/array/requirements/zero_sized_arrays.cc

## Purpose
Checks the special zero-sized-array rules around default construction, iterator equality, and unique sentinel values.

## Important APIs/Data Structures
`std::tr1::array<T, 0>`, `begin()`, `end()`, and sentinel identity.

## Control Flow
A single `test01()` covers three behaviors: zero-sized default/aggregate construction, `begin() == end()` within one zero-sized array, and uniqueness of the sentinel pointer across different zero-sized array element types. `main()` only calls the helper.

## Dependencies
Dependencies are `<tr1/array>`, `<testsuite_hooks.h>`. Runtime cases also depend on `VERIFY` from `<testsuite_hooks.h>`.

## Integration Points
This test lives in the TR1 container conformance area and focuses on one narrow contract at a time so that failures localize cleanly to a specific member, operator, or synopsis declaration.

## Risks
Coverage is intentionally narrow and example-driven. These checks are excellent at catching interface regressions but do not explore allocator behavior, constexpr behavior, ABI layout, or exhaustive iterator misuse.

## Test/Build Signals
DejaGnu directives are `No explicit DejaGnu directives in the file body.`. Files with `dg-do compile` are pure compile checks; the others expect a clean runtime pass with all `VERIFY` assertions satisfied.
