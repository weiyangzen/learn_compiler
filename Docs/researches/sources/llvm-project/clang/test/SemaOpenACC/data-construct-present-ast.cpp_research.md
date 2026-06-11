# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-present-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-present-ast.cpp`
- Purpose: AST regression for `present` on `data` constructs with bodies.
- Key symbols/config: `NormalUses` wraps a `for` loop in `data default(none) present(...)`; templated `TemplUses<auto &NTTP, T>` checks NTTP plus param, and instantiation through `CEVar`. FileCheck validates `present clause`, array-index lowering, loop body retention, and `SubstNonTypeTemplateParmExpr` in the instantiated tree.
- Integration/risk/study notes: This ties `present` to statement-bearing `data` constructs and tests its interaction with `default(none)`. Template/NTTP coverage is important because present is often used with dependent declarations in real code.
