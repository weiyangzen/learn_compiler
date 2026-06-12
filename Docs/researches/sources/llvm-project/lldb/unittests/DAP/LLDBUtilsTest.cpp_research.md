# Research: sources/llvm-project/lldb/unittests/DAP/LLDBUtilsTest.cpp

## Purpose
This test covers LLDB utility helpers used by the DAP adapter: extracting strings from `SBStructuredData`, converting `SBError` to `llvm::Error`, and mapping UTF-16 code-unit offsets to UTF-8 byte offsets.

## Important APIs/data structures
The file exercises `GetStringValue`, `ToError`, and `UTF16CodeunitToBytes`. It uses `SBStructuredData::SetFromJSON`, `SBError`, LLVM `Error`, `toString`, and Unicode examples including Latin extended characters and supplementary-plane emoji.

## Control flow
`GetStringValue` parses JSON strings, checks valid and invalid structured data, and validates empty strings. `ToError` checks that a successful `SBError` maps to success and a failing one preserves its error message. `UTF16Codeunits` enumerates valid byte-offset conversions and invalid offsets that split surrogate pairs or otherwise cannot map cleanly.

## Dependencies
The test depends on `LLDBUtils.h`, LLDB SB API headers, LLVM UTF conversion support, LLVM error support, and gtest.

## Integration points
These helpers sit between LLDB SB APIs and DAP protocol text/position conventions. UTF-16 conversion is especially important because DAP clients often use UTF-16 offsets while LLDB works with UTF-8 byte positions.

## Risks
The Unicode tests rely on hard-coded examples and do not cover malformed UTF-8 input. `GetStringValue` is tested only for top-level JSON strings, not objects, arrays, numbers, or nested data.

## Test/build signals
Passing tests show stable SB API bridging and offset conversion behavior. Failures point to LLDB structured-data changes, error conversion changes, or Unicode offset regressions.
