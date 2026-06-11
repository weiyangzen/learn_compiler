# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-if-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-if-ast.cpp`
- Purpose: AST regression for `if(...)` on `data`, `enter data`, `exit data`, and `host_data`.
- Key symbols/config: `NormalFunc(int j, float f)` checks concrete comparison lowering; `TemplFunc<T>` uses dependent static members, dependent type constructions, and a user-defined `operator bool` through `InstTy::BC`. FileCheck asserts construct-specific AST nodes plus the exact conversions (`IntegralToFloating`, `IntegralToBoolean`, `FloatingToBoolean`, `UserDefinedConversion`).
- Integration/risk/study notes: This file is high-signal for contextual-bool conversion handling inside OpenACC clauses. It also verifies dependent expressions remain unresolved in the pattern and are properly converted in the instantiated AST.
