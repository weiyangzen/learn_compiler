# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StdExceptionBaseclassCheck.h

## Purpose
Reports exception-like classes that do not inherit from `std::exception`, nudging custom exceptions toward the standard base type. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`StdExceptionBaseclassCheck` is a `ClangTidyCheck` using class declaration matchers for names or inheritance patterns that indicate exception classes. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StdExceptionBaseclassCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StdExceptionBaseclassCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Name-based exception detection can false positive on non-exception classes and miss exceptions with project-specific naming; inheritance through aliases or templates can complicate recognition.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include C++ declaration matching and diagnostics on class declarations; tests should include direct, indirect, and absent `std::exception` bases.
