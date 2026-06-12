# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/02_assoc_legendre/compile_2.cc

## Purpose
This compile-only test checks the `<math.h>`/global-name associated Legendre API surface.

## Important APIs/Data Structures
- `assoc_legendre`
- `assoc_legendref`
- `assoc_legendrel`
- Representative scalar inputs for all supported floating-point precisions.

## Control Flow
- `test01()` builds one sample call sequence using unqualified names.
- There is no `main()` and no assertions.

## Dependencies
- `<math.h>`
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
- It complements `compile.cc` by asserting C-header compatibility, not just `std::` namespace compatibility.

## Risks
- Header-only smoke coverage is shallow.
- It does not verify ABI, numeric behavior, or edge cases.

## Test/Build Signals
- `dg-do compile` indicates compile success is sufficient.
- C++11 is still the test language even though it includes `<math.h>`.
