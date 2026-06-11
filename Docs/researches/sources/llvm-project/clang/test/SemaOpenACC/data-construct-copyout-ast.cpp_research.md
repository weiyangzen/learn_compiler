# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyout-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyout-ast.cpp`
- Purpose: AST regression for `copyout`, deprecated aliases `pcopyout`/`present_or_copyout`, and `exit data` lowering.
- Key symbols/config: Mirrors the copyin AST test with `Global`, `GlobalArray`, `PointerParam`, templated `TemplUses`, and instantiated `CEVar`. FileCheck targets `OpenACCDataConstruct`/`OpenACCExitDataConstruct`, `zero`/`alwaysout` modifier capture, array section lowering, and instantiated `SubstNonTypeTemplateParmExpr`.
- Integration/risk/study notes: Important for verifying copyout-specific modifier semantics are preserved in AST, not just parsed. Template coverage ensures dependent expressions and alias spellings survive instantiation and PCH serialization.
