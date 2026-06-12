# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/02_assoc_legendre/compile.cc

## Purpose
This file is a compile-only coverage check for the `<cmath>` associated Legendre overload family.

## Important APIs/Data Structures
- `std::assoc_legendre`
- `std::assoc_legendref`
- `std::assoc_legendrel`
- Sample inputs: `float`, `double`, `long double`, and unsigned `l`/`m`.

## Control Flow
- `test01()` creates one representative input tuple and calls every overload form.
- No runtime path exists; successful compilation is the goal.

## Dependencies
- `<cmath>`
- Special-functions visibility via `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- This test validates that the declarations remain reachable in namespace `std`.
- It backs up the runtime tests by catching surface-level API regressions early.

## Risks
- No numeric validation.
- No check for overload return types beyond "compiles when discarded".

## Test/Build Signals
- `dg-do compile` makes build success the entire signal.
- Requires C++11 and the special-functions macro.
