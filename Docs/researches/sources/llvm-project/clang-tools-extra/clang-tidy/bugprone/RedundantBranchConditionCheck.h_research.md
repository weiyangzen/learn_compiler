# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/RedundantBranchConditionCheck.h

## Purpose
Finds nested branch conditions that repeat a condition variable already known to be true in an enclosing `if`, then offers removals that preserve side effects where possible. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`RedundantBranchConditionCheck` is a `ClangTidyCheck`; helpers use `ExprMutationAnalyzer`, alias detection, bound node IDs for outer/inner `if` statements, and lexer helpers for source-range fix-its. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `RedundantBranchConditionCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `RedundantBranchConditionCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. The matcher only handles limited binary condition shapes; alias analysis is conservative and can suppress real findings; fix-it correctness depends on exact source locations and side-effect handling.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Inline FIXME comments identify unsupported longer clauses and future alias tracking; build coverage needs AST matcher/fix-it tests for `&&`, `||`, compound bodies, comments, and mutation boundaries.
