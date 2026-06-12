# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantSmartptrGetCheck.h

## Purpose
Declares the C++ check that finds redundant smart pointer `.get()` calls.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, supports C++, overrides option storage, matcher registration, checking, requests `TK_IgnoreUnlessSpelledInSource`, and stores `IgnoreMacros`.

## Control Flow
Constructor initializes macro behavior; implementation handles all matcher and fix-it details.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration Points
Implemented by `RedundantSmartptrGetCheck.cpp` and registered as `readability-redundant-smartptr-get`.

## Risks
Traversal is limited to spelled source because replacements are textual. Macro option controls whether macro-origin get calls are skipped.

## Test/Build Signals
Build checks option serialization and language gate; behavioral tests should cover fix-it variants.
