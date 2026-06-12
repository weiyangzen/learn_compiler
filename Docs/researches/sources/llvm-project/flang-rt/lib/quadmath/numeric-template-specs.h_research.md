# Research: sources/llvm-project/flang-rt/lib/quadmath/numeric-template-specs.h

## Purpose

`numeric-template-specs.h` specializes generic numeric math traits for `CppTypeFor<Real,16>` so shared numeric templates can operate on REAL(16).

## Important APIs/Data Structures

Specializations are provided for `ABSTy`, `FREXPTy`, `ILOGBTy`, `ISINFTy`, `ISNANTy`, `LDEXPTy`, `QNANTy`, and `SQRTTy` over `F128Type`.

## Control Flow

Each specialization delegates to the corresponding `math-entries.h` backend caller or macro, replacing standard-library calls that may not support the target's REAL(16) type.

## Dependencies

It depends on `math-entries.h`, `numeric-templates.h`, and common `CppTypeFor` REAL(16) support.

## Integration Points

REAL(16) implementations of EXPONENT, FRACTION, MOD/MODULO, RRSPACING, SET_EXPONENT, SPACING, SQRT, NORM2, and RANDOM_NUMBER include this header before instantiating generic templates.

## Risks

Missing backend specializations cause runtime crashes through fallback callers. Any mismatch between `F128Type` and backend function signatures fails static assertions or produces ABI issues.

## Test/Build Signals

Build signals are successful trait specialization instantiation. Tests should cover every generic numeric template that depends on these traits for REAL(16).
