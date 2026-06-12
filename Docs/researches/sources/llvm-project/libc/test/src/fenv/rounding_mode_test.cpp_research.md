# Research: sources/llvm-project/libc/test/src/fenv/rounding_mode_test.cpp

## Purpose
Verifies setting and reading all standard floating-point rounding modes.

## Important APIs/Data Structures
Uses fegetround, fesetround, FEnvSafeTest, and fenv macros FE_TONEAREST, FE_UPWARD, FE_DOWNWARD, and FE_TOWARDZERO.

## Control Flow
A local RAII helper saves the original rounding mode and restores it in its destructor. The test sets each standard mode and immediately checks fegetround.

## Dependencies
Depends on libc fenv rounding functions, fenv macros, FEnvSafeTest, and UnitTest.

## Integration Points
Registered as rounding_mode_test in libc_fenv_unittests and supplies prerequisite confidence for math tests that change rounding modes.

## Risks
The test assumes all four standard modes are supported by the target. It does not check invalid rounding-mode inputs.

## Test/Build Signals
Runtime signal is fesetround returning zero and fegetround matching each requested standard mode, with original mode restored.
