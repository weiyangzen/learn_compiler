# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StringLiteralWithEmbeddedNulCheck.h

## Purpose
Reports string literals that contain embedded NUL characters where C/C++ APIs may truncate or misinterpret the literal. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`StringLiteralWithEmbeddedNulCheck` is a `ClangTidyCheck` with matchers for string literals and diagnostic logic that inspects literal contents. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StringLiteralWithEmbeddedNulCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StringLiteralWithEmbeddedNulCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Some binary-data literals intentionally contain NUL bytes; source spelling and escape sequences can make user intent hard to infer.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include literal-content scanning, embedded-NUL diagnostic paths, and tests for ordinary, wide, UTF, and concatenated literals.
