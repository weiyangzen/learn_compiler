# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-collapse-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-collapse-ast.cpp`
Purpose: AST dump test for `collapse` clauses, including plain integer constants, `force:` form, user-defined conversions, template NTTPs, unresolved dependent expressions, and instantiated constant folding. Symbols: `struct S` with `constexpr operator auto()`, `TemplUses<T,Value>`, and nested loops. Integration role: verifies `collapse` clause expression storage before and after instantiation, not just loop association. Risk/study note: dependent-expression preservation and conversion AST nodes are the key study points.
