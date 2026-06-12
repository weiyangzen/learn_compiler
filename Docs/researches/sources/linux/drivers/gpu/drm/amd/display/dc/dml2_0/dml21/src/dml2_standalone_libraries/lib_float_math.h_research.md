# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_standalone_libraries/lib_float_math.h

## Purpose

This header declares the standalone float math helper API used by DML2.1 calculation code.

## Important APIs/Data Structures

- Declares double-returning helpers for modulus, min/max, floor/ceil, absolute value, and round.
- Declares `math_max3`, `math_max4`, and `math_max5` for nested maximum calculations.
- Declares float-returning `math_pow`, `math_log`, and `math_log2`.
- Declares `math_log2_approx` for integer floor-log2 approximation.

## Control Flow

- The header has no executable control flow; it defines the contract implemented by `lib_float_math.c`.
- Callers choose these helpers instead of standard-library math to stay within the standalone DML calculation environment.

## Dependencies

- No external headers are included.
- Consumers must compile with the implementation file to satisfy all declarations.

## Integration Points

- Included by DCN4 PMO and SOC15 top code for timing, p-state, MCache, and stutter arithmetic.
- Provides a stable, minimal math interface for generated or hardware-sourced DML code.

## Risks

- Function names are generic but semantics differ from precise libm functions; callers must understand the approximation and integer-cast behavior.
- No type documentation is present beyond signatures, so units and expected value ranges are enforced by callers.

## Test/Build Signals

- Build signal: all prototypes should match the definitions in `lib_float_math.c`.
- Link signal: any file including this header must link with `lib_float_math.c` or an equivalent implementation.
