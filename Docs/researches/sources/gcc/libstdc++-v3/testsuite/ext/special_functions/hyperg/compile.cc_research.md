# Research: sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/compile.cc

## Purpose
- This compile-only test checks that the libstdc++ extension entry points for the hypergeometric function family are declared and callable for `float`, `double`, and `long double` when `__STDCPP_WANT_MATH_SPEC_FUNCS__` is enabled.

## Important APIs/Data Structures
- `__gnu_cxx::hyperg`, `hypergf`, and `hypergl` overload families

## Control Flow
- The file is compile- or link-oriented and relies on declarations/instantiations in namespace scope rather than a runtime driver.
- One helper creates scalar values for each floating-point category and calls every exposed overload once, making overload resolution the entire subject of the test.

## Dependencies
- Direct headers: `<cmath>`
- Harness directives: `// { dg-do compile { target c++11 } }`; `// { dg-options "-D__STDCPP_WANT_MATH_SPEC_FUNCS__" }`; `// { dg-skip-if "no extensions in strict dialects" { *-*-* } { "-std=c++*" } }`

## Integration Points
- Confirms the extension namespace remains wired to the math special functions feature gate used by libstdc++ headers.

## Risks
- This file only proves declarations and overload resolution, not numerical accuracy or runtime ABI behavior.

## Test/Build Signals
- Primary mode: `// { dg-do compile { target c++11 } }`
- Requires C++11 support for compilation or execution.
