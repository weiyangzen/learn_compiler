# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-collapse-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-collapse-ast.cpp`
- Purpose: AST regression for `collapse(...)`, including `force:` form, constexpr conversion, dependent expressions, and instantiated NTTPs.
- Key symbols/config: `S` provides `constexpr operator auto`; `NormalUses` checks constant and user-defined conversion cases; templated `TemplUses<T, Value>` checks NTTP counts and dependent expression `T{} + S{}`. FileCheck asserts `collapse clause` expression nodes, `ConstantExpr` folding when available, and attached nested `ForStmt`s.
- Integration/risk/study notes: This file captures the AST distinction between immediately folded counts and still-dependent collapse expressions. It is useful for studying how `force:` preserves non-tightly-nested semantics without changing clause representation.
