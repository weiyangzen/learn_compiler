# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/RawMemoryCallOnNonTrivialTypeCheck.h

## Purpose
Detects raw memory routines (`memset`, `memcpy`, `memmove`) applied to C++ record types where the operation is undefined or semantically unsafe because construction or copying is non-trivial. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`RawMemoryCallOnNonTrivialTypeCheck` derives from `ClangTidyCheck`; the implementation adds custom `AST_MATCHER`s for `CXXRecordDecl` trivial default construction and trivial copyability, plus option state for ignored function names. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `RawMemoryCallOnNonTrivialTypeCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `RawMemoryCallOnNonTrivialTypeCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. False negatives are possible through casts or wrapper functions not represented by the matcher; false positives can arise around intentionally byte-oriented storage patterns that still spell concrete class objects.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Build signals are matcher compilation, option serialization, and diagnostic text selection for the three raw-memory call families; no standalone test harness is embedded in these files.
