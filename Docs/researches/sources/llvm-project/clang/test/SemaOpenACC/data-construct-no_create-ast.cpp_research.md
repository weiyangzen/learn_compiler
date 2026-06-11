# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-no_create-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-no_create-ast.cpp`
- Purpose: AST regression for `no_create` and companion `present` clause on `data`.
- Key symbols/config: `NormalUses` checks array plus indexed pointer operand; templated `TemplUses<auto &NTTP, T, U>` uses `no_create(t) present(NTTP, u)` and instantiates through `CEVar`. FileCheck checks `OpenACCDataConstruct`, `no_create clause`, `present clause`, and instantiated `SubstNonTypeTemplateParmExpr`.
- Integration/risk/study notes: Unlike copy/create tests, there are no modifiers here; the interesting part is operand classification and NTTP substitution. It helps separate “presence-only” clauses from data movement clauses in AST lowering.
