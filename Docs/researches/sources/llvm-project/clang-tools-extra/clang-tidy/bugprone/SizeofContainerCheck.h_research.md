# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SizeofContainerCheck.h

## Purpose
Warns when `sizeof(container)` is used where the programmer probably meant container element count or storage size rather than the C++ object size. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SizeofContainerCheck` is a C++-only `ClangTidyCheck` using AST matchers for `sizeof` expressions on record types with container-like `size()` members. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SizeofContainerCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SizeofContainerCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Container detection is heuristic; custom classes with `size()` but meaningful object-size usage can false positive, while wrappers without recognizable members can be missed.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Build/test signals include C++ gating, ARRAYSIZE exclusion, record/container matching, and diagnostic location on the `sizeof` expression.
