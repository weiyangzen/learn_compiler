# Research: sources/llvm-project/clang/test/AST/ast-dump-attr-type.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-attr-type.cpp`
Purpose: checks how attributed types survive inside `decltype` and type aliases. `x` uses `_Nonnull`, `y` uses `[[clang::address_space(3)]]`, and aliases `Ty`/`Ty1` verify that `DecltypeType` preserves the sugar/underlying `AttributedType` structure. Integration is type sugar retention in AST dumps; risk is that pretty-print or sugar-folding changes will invalidate the exact node nesting.
