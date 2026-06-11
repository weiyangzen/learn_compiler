# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-use_device-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-use_device-ast.cpp`
- Purpose: AST regression for `host_data use_device(...)`.
- Key symbols/config: `NormalUses` uses `GlobalArray` and `PointerParam`; templated `TemplUses(T t)` uses a generic operand and instantiates with `int`. FileCheck expects `OpenACCHostDataConstruct`, `use_device clause`, and direct `DeclRefExpr` operands.
- Integration/risk/study notes: This is the positive AST counterpart to the stricter clause-sema tests. It confirms that host-data remains statement-bearing and that `use_device` can reference arrays or scalar lvalues at AST level.
