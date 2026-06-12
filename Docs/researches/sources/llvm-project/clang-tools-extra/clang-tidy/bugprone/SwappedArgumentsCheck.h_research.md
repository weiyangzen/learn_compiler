# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SwappedArgumentsCheck.h

## Purpose
Finds calls where two adjacent arguments appear swapped because each undergoes an implicit conversion to the other parameter type. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SwappedArgumentsCheck` uses helpers `ignoreNoOpCasts`, `isImplicitCastCandidate`, `areTypesSemiEqual`, and `areArgumentsPotentiallySwapped`, plus fix-it replacement creation. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SwappedArgumentsCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SwappedArgumentsCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Type similarity is intentionally approximate and can miss semantic swaps of same-type arguments; implicit conversions may be benign overload behavior; source replacement can fail in macro contexts.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include non-template matcher gating, implicit cast classification, used-argument tracking, and fix-it generation for swapped expressions.
