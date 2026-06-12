# Research: sources/llvm-project/flang-rt/lib/runtime/numeric.cpp

## Purpose
`numeric.cpp` implements scalar numeric intrinsic runtime entry points, including rounding/conversion helpers, floating classification, modular arithmetic, selected-kind queries, spacing/exponent helpers, and exponentiation.

## Important APIs/Data Structures
Local templates include `GetIntArgValue`, `Nint`, `Ceiling`, `Floor`, `IntMod`, `Scale`, `SelectedIntKind`, `SelectedLogicalKind`, `SelectedRealKind`, `Nearest`, `FPowI`, and `UPow`. Exported `RTDEF` symbols cover many kind-specialized forms such as `Ceiling*_*`, `Floor*_*`, `Nint*_*`, `Exponent*_*`, `Fraction*`, `IsFinite*`, `IsNaN*`, `Mod*`, `Modulo*`, `Nearest*`, `RRSpacing*`, `Scale*`, `SetExponent*`, `SelectedCharKind`, `SelectedIntKind`, `SelectedLogicalKind`, `SelectedRealKind`, `Spacing*`, `FPow*k/i`, and `UPow*`.

## Control Flow
Most entry points adapt arguments to a template or C math operation and return a kind-specialized result. Optional integer arguments are loaded by descriptor kind through `GetIntArgValue`. Modular arithmetic validates nonzero divisors. Selected-kind routines apply feature masks before returning a kind or negative failure code. Exponentiation uses exponentiation by squaring and handles negative/minimum integer exponents for real powers.

## Dependencies
The file includes public numeric declarations, numeric templates, terminator/tools, float128 support, and C math/limits headers.

## Integration Points
Compiler lowering calls these symbols for intrinsic operations that are not emitted inline or need runtime kind dispatch. The selected-kind functions must align with `iso_fortran_env_impl.cpp` and common type-kind definitions.

## Risks
Edge cases include integer overflow during result conversion, `MOD`/`MODULO` sign semantics, target-dependent real kind availability, REAL(10/16) support, IEEE NaN/finite classification, and exponent minimum-value negation. The file contains TODO gaps for some REAL(2/3) or complex kind coverage.

## Test/Build Signals
Tests should cover every exported kind variant enabled on the target, selected-kind masks and failure codes, divisor-zero crashes, negative modulo semantics, NaN/infinity classification, spacing/nearest around zero and infinities, and real power with negative and minimum integer exponents.
