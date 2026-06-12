# Research: sources/llvm-project/libc/test/UnitTest/ScanfMatcher.cpp

## Purpose
Implements format-section equality and diagnostics for scanf parser tests, rendering raw strings, flags, widths, length modifiers, output pointers, conversion names, and scan sets.

## Important APIs and Data Structures
functions/entrypoints `FormatSectionMatcher::match`, `FormatSectionMatcher::explainError`, `display`; macros `IF_FLAG_SHOW_FLAG`, `CASE_LM`.

## Control Flow
`FormatSectionMatcher::match` stores the actual section and compares it with the expected section. On mismatch, `explainError` calls `display` for expected and actual values to print field-level diagnostics.

## Dependencies
LLVM libc/test headers: `hdr/stdint_proxy.h`, `src/__support/FPUtil/FPBits.h`, `src/__support/macros/config.h`, `src/stdio/scanf_core/core_structs.h`, `test/UnitTest/StringUtils.h`, `test/UnitTest/Test.h`. Public/system headers: `ScanfMatcher.h`.

## Integration Points
Shared by downstream LLVM libc unit tests through `test/UnitTest/...` includes and the selected test backend.

## Risks
The main risk is drift between the test assumptions and the public or internal contracts they are intended to validate.

## Test and Build Signals
Successful compilation/linking of dependent UnitTest targets is the primary build signal; runtime value appears through dependent matcher/logging assertions.
