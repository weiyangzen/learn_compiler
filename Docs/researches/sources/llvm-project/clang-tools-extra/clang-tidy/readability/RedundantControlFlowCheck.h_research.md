# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantControlFlowCheck.h

## Purpose
Declares a clang-tidy check for removing redundant terminal `return` and `continue` statements.

## Important APIs/Data Structures
`RedundantControlFlowCheck` derives from `ClangTidyCheck`, overrides `registerMatchers` and `check`, and sets traversal to `TK_IgnoreUnlessSpelledInSource`.

## Control Flow
The implementation registers AST matchers for final statements in function and loop compound bodies. The header fixes the source-spelled traversal policy used by those matchers.

## Dependencies
Includes the clang-tidy base check header.

## Integration Points
Registered as `readability-redundant-control-flow`.

## Risks
No language gate is declared, so matcher behavior must stay valid across C/C++ modes supported by clang-tidy.

## Test/Build Signals
Build validates the virtual overrides. Tests should include traversal-sensitive cases such as implicit or macro-expanded statements.
