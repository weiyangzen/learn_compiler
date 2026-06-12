# Research: sources/llvm-project/flang/include/flang/Runtime/numeric.h

## Purpose
Declares typed runtime entry points for scalar numeric intrinsic functions and selected kind-selection/power helpers.

## Important APIs/Data Structures
- Uses `CppTypeFor<TypeCategory, kind>` to express Fortran kind-specific C++ signatures.
- Rounding/conversion groups: `Ceiling*_*`, `Floor*_*`, and `Nint*_*`.
- Floating inquiry/manipulation groups: `ErfcScaled*`, `Exponent*_*`, `Fraction*`, `IsNaN*`, `Nearest*`, `RRSpacing*`, `SetExponent*`, `Scale*`, and `Spacing*`.
- Remainder groups: `ModInteger*`, `ModReal*`, `ModuloInteger*`, and `ModuloReal*`.
- Kind selection: `SelectedCharKind`, `SelectedIntKind`, `SelectedIntKindMasked`, `SelectedLogicalKind`, `SelectedRealKind`, and `SelectedRealKindMasked`.
- Power helpers: `FPow*i`, `FPow*k`, and unsigned `UPow*`.

## Control Flow
Lowering selects the exact entry point based on operand and result kind. Some functions accept source location for diagnostics such as invalid MOD divisors. Feature macros gate availability of FP16, BF16, float80, float128, and 128-bit integer variants.

## Dependencies
Includes float128 support, `cpp-type.h`, and `entry-names.h`.

## Integration Points
Used by lowering and intrinsic folding fallback for numeric intrinsics whose implementation is centralized in the runtime. It integrates with type mapping from `cpp-type.h` and feature macros from common floating-point support headers.

## Risks
The declaration matrix must match target-supported kinds. Incorrect feature gates can produce missing symbols or unsupported instantiations. Edge cases include overflow converting real to integer, NaNs, infinities, signed zero, modulo semantics, and kind-selection masked arguments.

## Test/Build Signals
Tests should cover each intrinsic family over supported real/integer kinds, including exceptional values and source-location diagnostics. Build matrix should include targets with and without 128-bit integers, float80, float128, FP16, and BF16.
