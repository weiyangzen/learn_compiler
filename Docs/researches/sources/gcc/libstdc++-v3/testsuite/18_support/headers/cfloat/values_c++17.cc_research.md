# Research: sources/gcc/libstdc++-v3/testsuite/18_support/headers/cfloat/values_c++17.cc

## Purpose
Checks that constants from `<cfloat>` remain available and usable after including the C++ wrapper header.

## Important APIs/Data Structures
- The file is deliberately small and encodes its contract mostly through inclusion, declarations, and whether the translation unit is accepted by the harness.

## Control Flow
- There is no runtime path; the DejaGNU `compile (target c++17` action is itself the test.

## Dependencies
- Direct includes: `cfloat`, `values.cc`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- The library surface under test is `<cfloat>`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `<cfloat>`.

## Risks
- Header-surface tests are vulnerable to namespace pollution, macro leakage, signature drift, and accidental dependency on nonstandard transitive includes.

## Test/Build Signals
- Primary harness action: `compile (target c++17`.
- Relevant DejaGNU directives: `dg-do compile { target c++17`.
