# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-deviceptr-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-deviceptr-ast.cpp`
- Purpose: AST regression for `deviceptr` on `data` constructs.
- Key symbols/config: `NormalUses(float *PointerParam)` and templated `TemplUses(T *t)` wrap a `for` loop inside `#pragma acc data default(present) deviceptr(...)`. Checks target `OpenACCDataConstruct`, `deviceptr clause`, pointer `DeclRefExpr`, and body retention.
- Integration/risk/study notes: This pins that `deviceptr` is modeled as a clause on a statement-bearing `data` construct, not as a standalone directive. Template instantiation coverage ensures pointer parameter types remain precise after substitution.
