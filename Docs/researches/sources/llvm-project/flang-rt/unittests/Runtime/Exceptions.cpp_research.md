# Research: sources/llvm-project/flang-rt/unittests/Runtime/Exceptions.cpp

## Purpose
Tests Fortran runtime wrappers around floating-point exception environment operations.

## Important APIs/data structures
Uses runtime entry points `RTNAME(feclearexcept)`, `RTNAME(feraiseexcept)`, and `RTNAME(fetestexcept)`. Defines `FenvScope` to save/restore the host floating-point environment and `kAllSupported` as the mask of standard `FE_*` exceptions available on the platform.

## Control flow
Each test saves the fenv, clears/raises/tests exception masks through runtime wrappers, and validates flags. One test clears all raised flags, another raises each supported flag individually and checks for unwanted flags while tolerating platform-defined `FE_INEXACT`, and the last clears one flag while preserving another when both are available.

## Dependencies
Depends on public runtime exceptions API, `flang/Common/fp-control.h`, C `<cfenv>`, integer types, and GoogleTest.

## Integration points
Included in `RuntimeTests`; protects IEEE arithmetic flag handling and ensures compiler optimization does not elide wrapped fenv calls.

## Risks
Floating-point exception semantics are platform-dependent. Some platforms define no standard flags or raise `FE_INEXACT` alongside overflow/underflow, and the tests explicitly handle those cases.

## Test/build signals
Skips when required exception flags are absent; otherwise failures indicate runtime wrapper or compiler/fenv integration regressions.
