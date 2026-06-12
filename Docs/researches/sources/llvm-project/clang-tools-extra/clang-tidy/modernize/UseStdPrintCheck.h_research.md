# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdPrintCheck.h

## Purpose
Declares `UseStdPrintCheck`, the stateful clang-tidy check for print modernization.

## Important APIs/Data Structures
The class stores `Preprocessor *PP`, strict mode, printf/fprintf regex lists, replacement function names, an include inserter, and optional header setting.

## Control Flow
Its lifecycle includes preprocessor registration, option storage, matcher registration, diagnostics, and source-spelled traversal.

## Dependencies
Depends on `ClangTidyCheck` and `utils/IncludeInserter.h`.

## Integration Points
Integrated with language gating that requires C++23 when either default replacement is a standard print function.

## Risks
A configured custom replacement must still be semantically compatible with `FormatStringConverter`, even though the language gate is relaxed.

## Test/Build Signals
Build/test signals should verify option serialization and default `<print>` include behavior.
