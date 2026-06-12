# Research: sources/llvm-project/libc/test/src/math/smoke/NextUpTest.h

## Purpose
Provides common smoke tests for `nextup` functions.

## Important APIs/Data Structures
`NextUpTestTemplate<T>` is a `FEnvSafeTest` fixture with a `T (*)(T)` function pointer and typed floating-point constants.

## Control Flow
It verifies NaN preservation, then checks upward transitions around zeros, minimum subnormal/normal values, maximum finite values, and infinities.

## Dependencies
Uses `FEnvSafeTest`, `FPMatcher`, and `Test`.

## Integration Points
Concrete `nextup*` smoke tests include this header and bind the relevant libc function.

## Risks
Signed-zero and positive overflow-adjacent transitions are easy to mishandle when implemented by raw bit increment logic.

## Test/Build Signals
Passing tests indicate correct one-step upward movement and stable handling of NaNs and infinities.
