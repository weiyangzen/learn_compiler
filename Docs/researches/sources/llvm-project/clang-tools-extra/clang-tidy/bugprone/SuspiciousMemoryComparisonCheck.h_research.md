# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousMemoryComparisonCheck.h

## Purpose
Warns about suspicious `memcmp` usage, such as comparing arrays/objects with a size argument that does not match the compared object sizes. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousMemoryComparisonCheck` is a `ClangTidyCheck`; helper `tryEvaluateSizeExpr` evaluates size expressions and matcher logic binds `memcmp` call arguments. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousMemoryComparisonCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousMemoryComparisonCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Dynamic sizes and pointer decay can prevent reliable evaluation; intentional prefix comparisons may look suspicious; macros may obscure source intent.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include successful constant evaluation, branches for one- and both-side size mismatches, and diagnostics anchored at the `memcmp` call.
