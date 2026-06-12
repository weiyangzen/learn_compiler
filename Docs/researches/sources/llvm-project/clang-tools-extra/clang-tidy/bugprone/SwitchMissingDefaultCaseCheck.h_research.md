# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SwitchMissingDefaultCaseCheck.h

## Purpose
Warns when a `switch` statement has no `default` label, encouraging explicit handling of otherwise unmatched values. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SwitchMissingDefaultCaseCheck` is a `ClangTidyCheck` with a matcher for switch statements lacking default cases and optional handling for enum coverage. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`. Declared classes include `SwitchMissingDefaultCaseCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/ASTMatchers/ASTMatchers.h`. Declared classes include `SwitchMissingDefaultCaseCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Some enum switches intentionally omit default to get compiler exhaustiveness warnings; generated code and macros may make adding defaults undesirable.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include switch matcher behavior, default-label absence, and diagnostics for switches over integer and enum conditions.
