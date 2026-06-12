# Research: sources/llvm-project/libc/test/UnitTest/ScanfMatcher.h

## Purpose
Declares `FormatSectionMatcher`, a matcher for `scanf_core::FormatSection`, and exposes `EXPECT_SFORMAT_EQ` / `ASSERT_SFORMAT_EQ` convenience macros.

## Important APIs and Data Structures
classes/structs `FormatSectionMatcher`; functions/entrypoints `FormatSectionMatcher`; macros `EXPECT_SFORMAT_EQ`, `ASSERT_SFORMAT_EQ`.

## Control Flow
Callers consume this file through preprocessor expansion of `EXPECT_SFORMAT_EQ`, `ASSERT_SFORMAT_EQ`, which injects matcher, fixture, or compatibility behavior at compile time.

## Dependencies
LLVM libc/test headers: `src/__support/macros/config.h`, `src/stdio/scanf_core/core_structs.h`, `test/UnitTest/Test.h`. 

## Integration Points
Shared by downstream LLVM libc unit tests through `test/UnitTest/...` includes and the selected test backend.

## Risks
The main risk is drift between the test assumptions and the public or internal contracts they are intended to validate.

## Test and Build Signals
Successful compilation/linking of dependent UnitTest targets is the primary build signal; runtime value appears through dependent matcher/logging assertions.
