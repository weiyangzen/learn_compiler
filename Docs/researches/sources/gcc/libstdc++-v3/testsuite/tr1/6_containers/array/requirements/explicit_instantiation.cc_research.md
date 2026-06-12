# Research: sources/gcc/libstdc++-v3/testsuite/tr1/6_containers/array/requirements/explicit_instantiation.cc

## Purpose
Verifies that explicit instantiation of `std::tr1::array<int, 5>` compiles.

## Important APIs/Data Structures
`template class std::tr1::array<int, 5>`.

## Control Flow
There is no runtime flow. The file consists of one explicit template instantiation, so the compiler is forced to materialize the TR1 array specialization.

## Dependencies
Dependencies are `<tr1/array>`. Runtime cases also depend on `VERIFY` from `<testsuite_hooks.h>`.

## Integration Points
This test lives in the TR1 container conformance area and focuses on one narrow contract at a time so that failures localize cleanly to a specific member, operator, or synopsis declaration.

## Risks
Coverage is intentionally narrow and example-driven. These checks are excellent at catching interface regressions but do not explore allocator behavior, constexpr behavior, ABI layout, or exhaustive iterator misuse.

## Test/Build Signals
DejaGnu directives are `dg-do compile `. Files with `dg-do compile` are pure compile checks; the others expect a clean runtime pass with all `VERIFY` assertions satisfied.
