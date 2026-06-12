# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SizeofExpressionCheck.h

## Purpose
Catches a broad set of suspicious `sizeof` and `alignof` expression patterns such as `sizeof(sizeof(...))`, pointer-size confusion, comparisons to constants, and broken array-size formulas. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`SizeofExpressionCheck` stores eight warning options and defines custom matchers for integer literal thresholds, nested `sizeof`, `offsetof`, and type-size evaluation. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SizeofExpressionCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `SizeofExpressionCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. The matcher set is complex and has source FIXME notes for untested branches; dependent/incomplete types and macro-heavy formulas can be hard to classify without false positives.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include option defaults, conditional matcher installation, bound-node dispatch paths, and diagnostics for each suspicious pattern family.
