# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-create-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-create-ast.cpp`
- Purpose: AST test for `create`, deprecated aliases `pcreate`/`present_or_create`, and `data`/`enter data` node formation.
- Key symbols/config: `Global`, `GlobalArray`, `NormalUses`, templated `TemplUses`, and `CEVar` instantiation. Checks expect `OpenACCDataConstruct`/`OpenACCEnterDataConstruct`, `zero` modifier recording, `ArraySectionExpr` lowering, and correct dependent-to-instantiated node substitution.
- Integration/risk/study notes: This is the create-clause analogue of the copyin/copyout AST suite. It guards against regressions in alias handling and in how dependent expressions are reified after template instantiation or PCH import.
