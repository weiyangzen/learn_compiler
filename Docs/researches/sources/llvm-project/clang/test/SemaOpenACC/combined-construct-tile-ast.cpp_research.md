# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-tile-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-tile-ast.cpp`
Purpose: AST regression for `tile` clause operands and loop association depth. Important symbols/config: `S` with constexpr conversion operator, `tile(..., *)`, deep nested `for` trees, template `TemplUses<T,Value>`, dependent expressions `T{} + S{}` and NTTP arithmetic, plus instantiation checks. Dependencies/integration: validates AST storage for constant expressions, unresolved constructs, asterisk sizes, and nested associated loops on combined constructs. Risks/study notes: one of the richer AST tests; excellent reference for how `tile` operands print before and after substitution.
