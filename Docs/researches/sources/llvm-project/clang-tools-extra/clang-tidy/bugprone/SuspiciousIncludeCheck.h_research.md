# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousIncludeCheck.h

## Purpose
Warns when an implementation file appears to include another implementation file, such as `.cpp`-like files, instead of a header. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousIncludeCheck` derives from `ClangTidyCheck`, stores `IgnoredRegexString` and compiled `llvm::Regex`, and implements preprocessor include callbacks rather than AST matchers. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousIncludeCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousIncludeCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Extension-based classification is project-dependent; generated or amalgamated builds may intentionally include implementation files; regex mistakes can hide diagnostics.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include option serialization, regex validity, include callback registration, and diagnostics for source-like file extensions.
