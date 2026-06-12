# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/TaggedUnionMemberCountCheck.h

## Purpose
Compares the number of variants in a union-like record with the number of tag enum values to catch mismatched tagged-union definitions. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`TaggedUnionMemberCountCheck` stores `StrictMode`, counting-enum heuristic enablement, prefix/suffix option lists, and helpers for enum-name recognition and value counting. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `TaggedUnionMemberCountCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `TaggedUnionMemberCountCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Heuristics for associating tags and unions are naming/structure based; count sentinel enumerators require prefix/suffix configuration; strict mode can increase noise.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include option defaults, parsed prefix/suffix overrides, count comparisons, and separate diagnostics for too many/few union members.
