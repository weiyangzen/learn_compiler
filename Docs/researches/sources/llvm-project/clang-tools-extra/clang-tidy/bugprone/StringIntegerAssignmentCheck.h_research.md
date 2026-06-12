# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StringIntegerAssignmentCheck.h

## Purpose
Warns when integers are assigned or appended to strings where the integer will be interpreted as a character code rather than converted to decimal text. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`StringIntegerAssignmentCheck` defines a local `CharExpressionDetector`, matchers for string assignment-like operations, and fix-it generation for char literals, string literals, or `std::to_string`/`std::to_wstring`. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StringIntegerAssignmentCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StringIntegerAssignmentCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Expression classification is heuristic; some integer-to-character assignments are intentional; fix-its must preserve wide-character context and source spelling.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include matcher exclusions for case-conversion functions, `CharExpressionDetector` paths, and fix-it insertion for quoted chars, quoted strings, and `to_string` wrappers.
