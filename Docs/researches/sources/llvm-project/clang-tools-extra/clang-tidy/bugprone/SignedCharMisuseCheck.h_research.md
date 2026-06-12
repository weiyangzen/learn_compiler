# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SignedCharMisuseCheck.h

## Purpose
Detects likely misuse of `signed char` as character data or numeric values in conversions, comparisons, assignments, and container/string contexts. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SignedCharMisuseCheck` stores `DiagnoseSignedUnsignedCharComparisons` and `CharTypdefsToIgnore`; it uses helper predicates and matchers for signed-char expressions and typedef filtering. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SignedCharMisuseCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SignedCharMisuseCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Intentional byte buffers often use character types; typedef filtering can under- or over-suppress findings; implicit casts may obscure whether the signedness is intentional.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals are option serialization, ignored typedef parsing, comparison-specific diagnostics, and cases where signed char flows into non-character APIs.
