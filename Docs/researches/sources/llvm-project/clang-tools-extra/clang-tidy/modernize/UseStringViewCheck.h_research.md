# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStringViewCheck.h

## Purpose
Declares the `UseStringViewCheck` C++17 modernization check for replacing suitable string return types with string-view return types.

## Important APIs/Data Structures
State includes `CheckOverloadedFunctions`, `IgnoredFunctions`, and replacement class names for string, wstring, u8string, u16string, and u32string views.

## Control Flow
The header provides option, matcher, diagnostic, language, and traversal hooks plus private helpers for replacement type selection and parsing.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated with clang-tidy options `CheckOverloadedFunctions`, `IgnoredFunctions`, and `ReplacementStringViewClass`.

## Risks
The check changes public signatures, so downstream compatibility depends on user opt-in and accurate filtering.

## Test/Build Signals
Build/test signals include C++17 gating and option round-tripping for all replacement class mappings.
