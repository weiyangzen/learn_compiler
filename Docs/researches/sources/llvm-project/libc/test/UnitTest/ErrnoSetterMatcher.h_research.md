# Research: sources/llvm-project/libc/test/UnitTest/ErrnoSetterMatcher.h

## Purpose
Defines matchers that verify both a function result and the errno value it sets.

## Important APIs/Data Structures
`enum class CompareAction`, `struct Comparator`, `class ErrnoSetterMatcher`, `class ErrnoSetterMatcherBuilder`

## Control Flow
Template matchers capture expected values, inspect `libc_errno`, compare FP or integer results where applicable, and explain mismatches through the test logger.

## Dependencies
Includes: `src/__support/FPUtil/FPBits.h`, `src/__support/FPUtil/fpbits_str.h`, `src/__support/StringUtil/error_to_string.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/macros/properties/architectures.h`, `test/UnitTest/Test.h`.

## Integration Points
Included by unit or integration tests and by framework implementation sources in the listed test directories.

## Risks
Because these helpers are shared, assertion semantics, matcher types, and platform guards can affect large parts of the test suite.

## Test/Build Signals
Signals are successful compilation of tests that instantiate these helpers and runtime failures showing accurate diagnostics.
