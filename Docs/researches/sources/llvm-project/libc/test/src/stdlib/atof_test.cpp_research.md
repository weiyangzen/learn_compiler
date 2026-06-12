# Research: sources/llvm-project/libc/test/src/stdlib/atof_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/atof_test.cpp` provides smoke coverage for `atof`, relying on the heavier `strtod` tests for full conversion behavior.

## Important APIs/Data Structures
The key API is `LIBC_NAMESPACE::atof(const char *) -> double`. The test uses `FPBits<double>` and `ErrnoSetterMatcher::Succeeds` to compare exact binary output while checking that failure parsing does not set an error contract.

## Control Flow
`SimpleTest` converts `"123"` and compares the resulting double bit pattern. `FailedParsingTest` converts `"???"` and expects `0.0`, documenting that `atof` does not flag errors.

## Dependencies
Dependencies are `FPUtil/FPBits`, `src/stdlib/atof.h`, `ErrnoCheckingTest`, `ErrnoSetterMatcher`, `Test.h`, and `<stddef.h>`. CMake links `libc.src.stdlib.atof` and errno support.

## Integration Points
It integrates the convenience `atof` entry point with the shared string-to-double implementation while avoiding duplicate exhaustive conversion cases.

## Risks
Risk is intentionally shallow coverage: whitespace, signs, exponents, overflow, and NaNs are expected to be covered by `strtod_test.cpp`, not here.

## Test/Build Signals
Build signal: the errno-checking fixture and matcher compile with `atof`. Test signal: a valid integer string converts exactly and invalid input returns zero without error signaling.
