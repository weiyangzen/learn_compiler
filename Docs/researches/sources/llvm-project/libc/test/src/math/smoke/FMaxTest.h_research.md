# Research: sources/llvm-project/libc/test/src/math/smoke/FMaxTest.h

## Purpose
`FMaxTest.h` defines typed smoke tests for classic `fmax` variants. It verifies that NaN is ignored when paired with a number, infinities compare correctly, signed-zero tie behavior is preserved, and finite samples return the greater operand.

## Important APIs/Data Structures
`FMaxTest<T>` derives from `FEnvSafeTest` and defines `FMaxFunc = T (*)(T, T)`. It uses special constants and storage metadata from `DECLARE_SPECIAL_CONSTANTS(T)`. `LIST_FMAX_TESTS` emits test cases for NaN, infinities, zeros, and a sampled range.

## Control Flow
`testNaN` checks numeric fallback for single NaN and NaN return for two NaNs. `testInfArg` and `testNegInfArg` cover infinity ordering. `testBothZero` defines signed-zero tie outcomes. `testRange` walks paired storage values from low and high ends, skips inf/NaN and zero-zero pairs, then expects the larger operand.

## Dependencies
The header includes `CPP/algorithm.h`, `FEnvSafeTest`, `FPMatcher`, and the unit-test framework. It depends on exact FP comparison helpers for signed-zero distinctions.

## Integration Points
Concrete `fmax*` smoke tests include this header and pass the target libc function to `LIST_FMAX_TESTS`. The smoke CMake file wires it for multiple floating formats.

## Risks
The range sweep is sampled and avoids zero-zero comparisons because those are handled separately. The NaN tests do not distinguish every payload or signaling-NaN exception behavior; those are covered by newer maximum-number variants.

## Test/Build Signals
Passing tests show `fmax` implements numeric preference over quiet NaN, correct infinity ordering, expected signed-zero ties, and ordinary max behavior for sampled finite values.
