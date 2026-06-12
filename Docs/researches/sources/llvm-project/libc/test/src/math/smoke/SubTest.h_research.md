# Research: sources/llvm-project/libc/test/src/math/smoke/SubTest.h

## Purpose
Provides reusable smoke tests for generic floating-point subtraction helpers.

## Important APIs/Data Structures
`SubTest<OutType, InType>` is a `FEnvSafeTest` fixture taking `OutType (*)(InType, InType)`, with typed constants and `Sign` support.

## Control Flow
The suite covers special values, invalid operations, range errors, inexact results, mixed signs, and signed-zero result rules.

## Dependencies
Uses errno and fenv macros, OS property macros, `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete subtraction tests bind this template to generic fputil subtraction implementations and type combinations.

## Risks
Subtraction combines cancellation, signed-zero selection, overflow/underflow, and NaN/inf invalid forms; platform errno behavior may also vary.

## Test/Build Signals
Passing tests signal correct special-case arithmetic, error signaling, signed zero, and inexact behavior.
