# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/FileExtensionsUtils.h

## Purpose
Declares utilities and defaults for configurable header/implementation file extension handling in clang-tidy.

## Important APIs/Data Structures
Exports location classifiers, `defaultHeaderFileExtensions`, `defaultImplementationFileExtensions`, `defaultFileExtensionDelimiters`, `parseFileExtensions`, `getFileExtension`, and `isFileExtension`. Uses `FileExtensionsSet` and `std::optional<StringRef>`.

## Control Flow
Inline defaults return semicolon-separated extension strings and delimiter choices. Other behavior is implemented in the `.cpp` file.

## Dependencies
Includes `../FileExtensionsSet.h`, Clang `SourceLocation`/`SourceManager`, LLVM `SmallSet`/`StringRef`, and `<optional>`.

## Integration Points
Part of `clangTidyUtils`; consumed by option parsing and checks that honor `HeaderFileExtensions` and `ImplementationFileExtensions`.

## Risks
The default header extension string includes an empty extension entry before `h`, `hh`, `hpp`, and `hxx`; callers must parse and interpret that consistently.

## Test/Build Signals
Compilation validates declarations. Functional tests should exercise option parsing and file classification through clang-tidy config behavior.
