# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/07_conf_hyperg/compile_cxx17.cc

## Purpose
This compile-only regression test checks that `std::tr1::conf_hyperg` remains available in strict C++17 mode even when the corresponding function is not provided in namespace `std`.

## Important APIs/Data Structures
- `std::tr1::conf_hyperg`
- A single call expression cast to `(void)` to suppress unused-result concerns

## Control Flow
- `test01` makes one call to `std::tr1::conf_hyperg(1.0, 2.0, 3.0)`.
- The surrounding comment explains the contract being guarded: TR1 should still expose the hypergeometric function in strict C++17 mode.

## Dependencies
- `<tr1/cmath>`

## Integration Points
- This is a language-mode compatibility test rather than a math-correctness test.
- It specifically verifies the interaction between TR1 back-compat namespaces and the C++17 standard-library surface.

## Risks
- It does not test execution or precision.
- It covers only one function name and one language mode, so broader namespace regressions might still require companion tests.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }` binds the test to C++17-capable targets.
- `// { dg-add-options strict_std }` is the key signal: the test is meant to fail if strict mode incorrectly drops `std::tr1::conf_hyperg`.
