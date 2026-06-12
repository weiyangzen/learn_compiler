# Research: sources/llvm-project/libc/test/UnitTest/FPMatcher.h

## Purpose
Defines floating-point and complex floating-point matchers plus FP test fixtures for LLVM libc math tests.

## Important APIs/Data Structures
Key APIs/data structures include `FPMatcher`, `CFPMatcher`, `FPTest`, matcher factories, FPBits formatting, errno/fenv checking helpers, and rounding-mode utilities.

## Control Flow
Matchers compare exact FP bit patterns while treating NaN equality intentionally; fixtures combine errno and fenv state checks around math function calls.

## Dependencies
Includes: `src/__support/CPP/array.h`, `src/__support/CPP/type_traits.h`, `src/__support/FPUtil/FEnvImpl.h`, `src/__support/FPUtil/FPBits.h`, `src/__support/FPUtil/fpbits_str.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/macros/optimization.h`, `src/__support/macros/properties/architectures.h`, `test/UnitTest/ErrnoCheckingTest.h`, ...

## Integration Points
Included by unit or integration tests and by framework implementation sources in the listed test directories.

## Risks
Because these helpers are shared, assertion semantics, matcher types, and platform guards can affect large parts of the test suite.

## Test/Build Signals
Signals are successful compilation of tests that instantiate these helpers and runtime failures showing accurate diagnostics.
