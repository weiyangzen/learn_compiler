# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/12_ellint_2/compile_2.cc

## Purpose
This file checks the global-name `<math.h>` declarations for the second-kind elliptic integral API.

## Important APIs and Data Structures
- Global `ellint_2`, `ellint_2f`, and `ellint_2l`.
- `atan2` from the C header to form the angle input.

## Control Flow
`test01()` prepares typed arguments and calls the unqualified names. Successful compilation is the pass condition.

## Dependencies
- `<math.h>`.
- C++11 compile-only DejaGNU directives.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__`.

## Integration Points
This complements `compile.cc` by validating the C-header compatibility surface rather than only the `std::` interface.

## Risks
- It is susceptible to header export-policy changes.
- No runtime behavior is checked.

## Test/Build Signals
- The absence of `std::` qualifiers and the use of `<math.h>` are the defining build signals for this probe.

