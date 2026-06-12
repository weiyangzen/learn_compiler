# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StandaloneEmptyCheck.h

## Purpose
Warns when the result of `empty()` is ignored, and suggests `clear()` when an appropriate non-const zero-argument clear method exists. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`StandaloneEmptyCheck` uses AST matchers for member and non-member `empty` calls, `HeuristicResolver` to find `clear`, and helper logic for parent conditions/statement expressions. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StandaloneEmptyCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StandaloneEmptyCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. `empty()` may be intentionally called for side effects in unusual APIs; `clear()` lookup is heuristic and qualifier-sensitive; source text replacement can be blocked by macros or unusual formatting.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include separate member/non-member matchers, skipped control-flow contexts, `clear()` candidate lookup, and fix-it replacement text generation.
