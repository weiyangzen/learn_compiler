# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/01_assoc_laguerre/compile_2.cc

_Specification anchor in source: 5.2.1.1 assoc_laguerre_

## Purpose
This file is a compile-only API-visibility test for the TR1 special function family `assoc_laguerre`. It confirms that the overload set for `float`, `double`, and `long double` is declared and callable through the global/free-function interface selected by the header.

## Important APIs/Data Structures
- Function overloads exercised: `assoc_laguerre`, `assoc_laguerref`, and `assoc_laguerrel`.
- The test uses representative scalar inputs and the appropriate integer parameters for the function family.
- There are no helper structs or reference tables; the focus is purely on declaration visibility and overload resolution.

## Control Flow
- The file defines `test01` and creates sample `float`, `double`, and `long double` values.
- It then makes direct calls to the `assoc_laguerre` overload set using those values.
- No return values are checked; success means the translation unit compiles with the expected declarations in scope.

## Dependencies
- Depends on `<tr1/math.h>` for TR1 special-function declarations.
- Does not include `testsuite_hooks.h` because no runtime assertions are needed.

## Integration Points
- Confirms the public header entry point for TR1 special functions matches the documented calling style.
- Separates name-lookup coverage from the heavier value-check and NaN-propagation tests in the same folder.

## Risks
- Compile-only coverage cannot detect numerical inaccuracies or domain-handling bugs.
- An overload could compile successfully but still produce incorrect results at runtime.

## Test/Build Signals
- Contains `dg-do compile`, so only successful compilation is required.
- The file has no `main`; it is meant to validate declarations, not execution.
