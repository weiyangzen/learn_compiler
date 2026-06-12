# Research: sources/llvm-project/libc/test/UnitTest/FPExceptMatcher.h

## Purpose
Defines libc test support declarations and inline/template utilities in `FPExceptMatcher.h`.

## Important APIs/Data Structures
`class FPExceptMatcher`, `class FunctionCaller`, `struct Callable`

## Control Flow
Control flow is mostly macro expansion or template dispatch at test compile time; runtime behavior is supplied by the matching `.cpp` files where present.

## Dependencies
Includes: `src/__support/macros/config.h`, `test/UnitTest/Test.h`, `test/UnitTest/TestLogger.h`.

## Integration Points
Included by unit or integration tests and by framework implementation sources in the listed test directories.

## Risks
Because these helpers are shared, assertion semantics, matcher types, and platform guards can affect large parts of the test suite.

## Test/Build Signals
Signals are successful compilation of tests that instantiate these helpers and runtime failures showing accurate diagnostics.
