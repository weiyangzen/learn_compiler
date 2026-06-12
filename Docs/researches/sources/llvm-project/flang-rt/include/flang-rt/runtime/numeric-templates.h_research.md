# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/numeric-templates.h

## Purpose

`numeric-templates.h` implements shared templates for numeric intrinsics such as `EXPONENT`, `FRACTION`, `SET_EXPONENT`, `MOD`, `MODULO`, `RRSPACING`, `SPACING`, and `ERFC_SCALED`, plus wrapper traits for basic math operations.

## Important APIs/Data Structures

Key templates include `MaxOrMinIdentity`, `MinValue`, `ABSTy`, `FREXPTy`, `ILOGBTy`, `ISINFTy`, `ISNANTy`, `LDEXPTy`, `MAXTy`, `MINTy`, `QNANTy`, `SQRTTy`, `Exponent`, `Fraction`, `SetExponent`, `RealMod`, `RRSpacing`, `Spacing`, and `ErfcScaled`.

## Control Flow

Intrinsic entry points instantiate these templates for a category/kind. Special cases handle NaN, infinities, zero, signed zero, overflowed exponent adjustments, exact integer remainders, standard-library `fmod` for native floats, and a precision-preserving long-division fallback for extended real types.

## Dependencies

It depends on `terminator.h`, `tools.h`, common float128 feature macros, `erfc-scaled`, `CppTypeFor`, and standard math/numeric limits. Quadmath support specializes these traits in `lib/quadmath/numeric-template-specs.h`.

## Integration Points

Runtime numeric source files and the REAL(16) quadmath wrappers use these templates to keep scalar intrinsic semantics consistent across normal and extended floating kinds.

## Risks

The `__float128` constants assume a specific binary layout and crash if the check fails. `RealMod` must preserve Fortran signed-zero and MOD/MODULO differences. `ApplyFloatingPointKind` can reject REAL(16) math-dependent operations unless quadmath entries are linked.

## Test/Build Signals

Build signals are template instantiation for all supported kinds. Test signals include IEEE edge cases, division-by-zero termination for MOD/MODULO, exact integer fast paths, huge exponent arguments, TINY/SPACING behavior, and REAL(16) specialization coverage.
