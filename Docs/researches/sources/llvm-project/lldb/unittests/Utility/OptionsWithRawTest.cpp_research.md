# Research: sources/llvm-project/lldb/unittests/Utility/OptionsWithRawTest.cpp

## Purpose
Tests parsing of command options separated from raw suffix text by `--`.

## Important APIs/Data Structures
Uses `OptionsWithRaw`, `Args`, and `StringList` through `lldb/Utility/Args.h`. Important accessors are `HasArgs`, `GetRawPart`, `GetArgString`, `GetArgStringWithDelimiter`, and `GetArgs().GetArgumentArrayRef()`.

## Control Flow
Tests cover empty/whitespace-only input, option-like text without delimiter, delimiter not preceded by option-looking arguments, quoted `--`, empty raw suffix, whitespace suffix rules, leading whitespace before options, single/multiple word suffixes, unterminated and terminated quotes in the raw suffix, and a delimiter with no parsed args.

## Dependencies
Depends on `lldb/Utility/Args.h`, `StringList.h`, and GTest.

## Integration Points
Used by commands that parse LLDB options first and pass trailing raw expressions/commands unchanged.

## Risks
Raw suffix parsing intentionally ignores quotes after the delimiter. A single space after `--` is treated as separator, while two spaces preserve one raw-space suffix.

## Test/Build Signals
Included in `UtilityTests`; failures indicate option/raw delimiter behavior changed.
