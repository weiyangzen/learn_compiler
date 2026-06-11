# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-delete-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-delete-ast.cpp`
- Purpose: AST regression for `exit data delete(...)`.
- Key symbols/config: `GlobalArray`, `PointerParam[Global]`, templated `TemplUses(T t)`, and a simple instantiation through `int i`. FileCheck expects `OpenACCExitDataConstruct`, `delete clause`, `DeclRefExpr` for variables, and `ArraySubscriptExpr` lowering for indexed access.
- Integration/risk/study notes: This pins delete-clause AST shape for plain and templated operands. Coverage is intentionally narrow because delete has no modifier set here; the risk area is expression classification and template substitution.
