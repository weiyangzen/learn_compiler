# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/random_shuffle/deprecated.cc

## Purpose
Diagnostic coverage for deprecated `std::random_shuffle` overloads. The source exists to ensure the declarations are still present for the configured language mode and that the hosted build emits the expected warning.

## Important APIs/Data Structures
The two overloads of `std::random_shuffle` are the only APIs that matter here: the iterator-only overload and the overload that accepts a user-supplied random function. `test_depr` is intentionally tiny because the dg warning annotations, not runtime behavior, carry the test's meaning.

## Control Flow
`test_depr` calls both deprecated overloads. The dg annotations attached to those lines define the expected outcome, so the interesting flow is the compiler diagnostic stream rather than execution.

## Dependencies
Direct includes are <algorithm>. The source also depends on the GCC testsuite harness named by those headers, such as `testsuite_hooks.h` for `VERIFY`, `testsuite_iterators.h` for iterator wrappers, `testsuite_api.h`/`testsuite_character.h` for explicit-instantiation types, or `testsuite_rvalref.h` for move-focused fixtures.

## Integration Points
This source integrates with the diagnostic side of the testsuite. The dg metadata (`dg-do compile; dg-add-options using-deprecated; dg-require-effective-target hosted; dg-warning "deprecated" "" {target c++14 14; dg-warning "deprecated" "" {target c++14 17`) is as important as the code because the expected warning text is part of the pass criteria.

## Risks
The file is intentionally about diagnostics, so it will not catch semantic regressions in the deprecated algorithm itself.

## Test/Build Signals
dg directives: `dg-do compile; dg-add-options using-deprecated; dg-require-effective-target hosted; dg-warning "deprecated" "" {target c++14 14; dg-warning "deprecated" "" {target c++14 17`.
