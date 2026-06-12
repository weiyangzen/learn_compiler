# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UniqueptrDeleteReleaseCheck.h

## Purpose
Declares the C++ check that replaces `delete <unique_ptr>.release()` with a reset-style operation.

## Important APIs/Data Structures
`UniqueptrDeleteReleaseCheck` derives from `ClangTidyCheck`, supports C++, overrides matcher registration, checking, option storage, and requests `TK_IgnoreUnlessSpelledInSource`. It stores `PreferResetCall`.

## Control Flow
The constructor reads the preferred rewrite style; implementation matches delete/release expressions and emits fix-its.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented in `UniqueptrDeleteReleaseCheck.cpp` and registered as `readability-uniqueptr-delete-release`.

## Risks
The option changes emitted code shape and should be covered in tests.

## Test/Build Signals
Build checks option hook signatures. Runtime tests should assert both rewrite modes.
