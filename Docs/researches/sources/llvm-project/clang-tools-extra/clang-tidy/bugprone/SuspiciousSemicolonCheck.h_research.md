# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousSemicolonCheck.h

## Purpose
Warns on suspicious standalone semicolons after control statements where an empty body was likely accidental. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousSemicolonCheck` is a `ClangTidyCheck` matching null statements in control-flow contexts and analyzing source layout for suspiciousness. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousSemicolonCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousSemicolonCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Intentional empty loops or sentinel statements can false positive; formatting heuristics can be affected by macros or unusual style.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include matcher coverage for null statement bodies and source-location heuristics; tests should cover intentional compact forms and accidental newline-separated semicolons.
