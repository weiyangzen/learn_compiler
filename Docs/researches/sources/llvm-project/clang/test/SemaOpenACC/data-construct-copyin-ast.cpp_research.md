# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyin-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copyin-ast.cpp`
- Purpose: AST regression for `#pragma acc data/enter data` `copyin`, deprecated aliases `pcopyin`/`present_or_copyin`, and PCH replay via `-emit-pch` plus `-ast-dump-all`.
- Key symbols/config: `Global`, `GlobalArray`, `NormalUses`, templated `TemplUses<auto &NTTP, T, U>`, and instantiation through `CEVar`. FileCheck asserts `OpenACCDataConstruct`/`OpenACCEnterDataConstruct`, clause modifier spelling/order, `ArraySubscriptExpr`/`ArraySectionExpr`, and template substitution nodes like `SubstNonTypeTemplateParmExpr`.
- Integration/risk/study notes: This pins semantic-to-AST lowering for copyin clauses across normal, dependent, and instantiated forms. High-value checks are deprecated alias normalization, readonly/always modifier capture, and preserving dependent expressions through instantiation and PCH.
