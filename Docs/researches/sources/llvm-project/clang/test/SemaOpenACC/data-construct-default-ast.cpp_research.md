# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-default-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-default-ast.cpp`
- Purpose: AST regression for `default(none|present)` on `data` constructs, including `_Pragma` spelling and template instantiation.
- Key symbols/config: `NormalFunc`, templated `TemplFunc<T>`, nested `typename T::type`, and concrete `S::type=int`. FileCheck asserts `OpenACCDataConstruct` plus the `default(...)` clause and verifies instantiated local types in loop bodies.
- Integration/risk/study notes: This ensures `default` is represented as a first-class AST clause and behaves the same under pragma tokens and `_Pragma`. Template checks matter because the directive wraps dependent declarations inside the construct body.
