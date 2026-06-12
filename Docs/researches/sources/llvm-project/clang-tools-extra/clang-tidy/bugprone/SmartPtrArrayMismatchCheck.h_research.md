# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SmartPtrArrayMismatchCheck.h

## Purpose
Provides common logic for smart-pointer checks that diagnose scalar smart pointer template arguments initialized from `new[]`, then suggest array template arguments. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SmartPtrArrayMismatchCheck` is a base `ClangTidyCheck` with virtual `getSmartPointerClassMatcher()`, node ID constants, smart pointer name state, parent-declaration helpers, and fix-it insertion logic. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SmartPtrArrayMismatchCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SmartPtrArrayMismatchCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Fix-its depend on recoverable template specialization source locations; multi-declarator statements and macros are guarded but can limit fixes; aliases may evade class matching.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Build/test signals include virtual matcher overrides, scalar vs array `new`, declaration parent lookup, range-fixability checks, and fix-it insertion of `[]`.
