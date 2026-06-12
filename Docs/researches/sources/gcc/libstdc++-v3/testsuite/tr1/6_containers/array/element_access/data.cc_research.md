# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/array/element_access/data.cc

## Purpose
Checks that `data()` points at the first stored element for mutable and const arrays.

## Important APIs/Data Structures
`array::data` and pointer dereference.

## Control Flow
A single `test01()` runs one mutable-access case and one const-access case, binds the returned reference or pointer, and verifies the observed value. `main()` just invokes the helper.

## Dependencies
Dependencies are `<tr1/array>`, `<testsuite_hooks.h>`. Runtime cases also depend on `VERIFY` from `<testsuite_hooks.h>`.

## Integration Points
This test lives in the TR1 container conformance area and focuses on one narrow contract at a time so that failures localize cleanly to a specific member, operator, or synopsis declaration.

## Risks
Coverage is intentionally narrow and example-driven. These checks are excellent at catching interface regressions but do not explore allocator behavior, constexpr behavior, ABI layout, or exhaustive iterator misuse.

## Test/Build Signals
DejaGnu directives are `No explicit DejaGnu directives in the file body.`. Files with `dg-do compile` are pure compile checks; the others expect a clean runtime pass with all `VERIFY` assertions satisfied.
