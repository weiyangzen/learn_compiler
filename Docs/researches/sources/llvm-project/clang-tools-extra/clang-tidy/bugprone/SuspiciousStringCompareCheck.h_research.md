# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousStringCompareCheck.h

## Purpose
Detects suspicious use of string comparison functions where the integer result is treated as boolean, compared to nonzero constants, or negated in misleading ways. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SuspiciousStringCompareCheck` stores `WarnOnImplicitComparison` and `WarnOnLogicalNotComparison`; matchers identify configured string compare calls and surrounding comparison operators. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousStringCompareCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SuspiciousStringCompareCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Some projects intentionally use strcmp truthiness; comparison to specific values can be correct but nonportable if assuming exact magnitude; options must tune legacy code noise.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include option serialization, implicit-comparison matcher coverage, logical-not matcher coverage, and diagnostic branching by bound node.
