# Research: sources/linux/include/asm-generic/bitops/const_hweight.h

## Purpose
Provides compile-time and runtime population-count macros for constant and nonconstant values.

## Important APIs/Data Structures
Defines `__const_hweight8/16/32/64`, public `hweight8/16/32/64`, strict constant macros `HWEIGHT8/16/32/64`, and `HWEIGHT`. Runtime fallbacks call `__arch_hweight*`.

## Control Flow
Macros use `__builtin_constant_p` to select pure constant arithmetic for compile-time inputs or architecture hweight helpers for runtime inputs. Strict `HWEIGHT*` forms use `BUILD_BUG_ON_ZERO` to reject nonconstant arguments.

## Dependencies
Depends on compiler constant detection, `BUILD_BUG_ON_ZERO`, integer casts, and `__arch_hweight*` helpers.

## Integration Points
Used by bitops, masks, static assertions, bitmap sizing, and code that needs constant-folded bit counts.

## Risks
Macro arguments are expanded multiple times in constant expressions, so side-effecting arguments should be avoided. Strict constant macros intentionally fail builds for nonconstant inputs.

## Test/Build Signals
Build-time assertions and bitops tests validate constant folding and runtime fallback equivalence for representative values.
