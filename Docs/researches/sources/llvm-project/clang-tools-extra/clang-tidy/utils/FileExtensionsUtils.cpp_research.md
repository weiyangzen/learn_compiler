# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/FileExtensionsUtils.cpp

## Purpose
Implements helpers for parsing file-extension option strings and classifying source locations or filenames as headers/implementations based on extension sets.

## Important APIs/Data Structures
Implements `isExpansionLocInHeaderFile`, `isPresumedLocInHeaderFile`, `isSpellingLocInHeaderFile`, `parseFileExtensions`, `getFileExtension`, and `isFileExtension`. Uses `FileExtensionsSet` and `std::optional<StringRef>`.

## Control Flow
Location helpers convert a `SourceLocation` to expansion, presumed, or spelling filename and delegate to `isFileExtension`. `parseFileExtensions` splits on the first delimiter present from a delimiter set, trims each suffix, requires alphanumeric extension names, and fills the target set. `getFileExtension` extracts the path extension, strips the dot, and checks membership in the configured set.

## Dependencies
Depends on `FileExtensionsUtils.h`, Clang character/source utilities, LLVM path support, and `std::optional`.

## Integration Points
Used by clang-tidy configuration and checks that need to distinguish header files from implementation files under configurable extension lists.

## Risks
`parseFileExtensions` only splits on one delimiter type: the first delimiter from `Delimiters` that appears in the input. Empty extension handling depends on split behavior and alphanumeric validation. Filenames without extensions return no match.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Tests should cover semicolon/comma parsing, invalid characters, empty extension defaults, and expansion/presumed/spelling location differences.
