# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-detach-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-detach-ast.cpp`
- Purpose: AST regression for `exit data ... detach(...)`.
- Key symbols/config: `Global`, `PointerParam`, and templated `TemplUses(T *t)` with instantiated `int *`. FileCheck asserts `OpenACCExitDataConstruct` containing both `copyout` and `detach` clauses, with pointer-typed `DeclRefExpr` operands.
- Integration/risk/study notes: The file is small but important because `detach` is pointer-specific and only valid on `exit data`. It confirms no extra wrapper nodes appear around direct pointer operands during template instantiation.
