# Research: sources/gcc/libgfortran/intrinsics/erfc_scaled_inc.c

## Purpose
This include file contains the shared approximation algorithm used by `erfc_scaled.c` to instantiate `ERFC_SCALED` for multiple floating-point kinds.

## Important APIs/Data Structures
The textual interface is controlled by preprocessor macros such as `KIND`, `TYPE`, and `KIND_SUFFIX`, and it emits one function of the form `erfc_scaled_r<KIND>(TYPE)`. The implementation defines kind-specific coefficient tables and helper constants like `SQRPI` and `THRESH`.

## Control Flow
After kind specialization through macros, the generated function evaluates the netlib-derived approximation in different argument regions using precomputed polynomial coefficients. The algorithm is designed to avoid catastrophic cancellation by working directly in the scaled complementary-error-function space instead of computing plain `erfc` first.

## Dependencies
It depends on the includer to define `KIND`, select the correct real type and available math helpers, and provide `libgfortran` numeric macros. It is not a standalone compilation unit.

## Integration Points
`erfc_scaled.c` includes this file repeatedly to create concrete entry points for several real kinds. Its structure mirrors other libgfortran include-generated numerical kernels.

## Risks
Because it is include-generated, any macro mismatch in the parent file can silently create the wrong symbol or numeric type. Numerical risk centers on coefficient accuracy, argument-region transitions, and target-specific math helper availability.

## Test/Build Signals
Build validation comes from successful multi-kind instantiation without macro collisions. Runtime tests should stress region boundaries, very small and very large arguments, and cross-kind consistency against trusted references.
