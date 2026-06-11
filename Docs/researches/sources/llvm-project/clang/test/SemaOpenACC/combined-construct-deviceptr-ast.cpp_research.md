# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-deviceptr-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-deviceptr-ast.cpp`
Purpose: AST/FileCheck coverage for `deviceptr` on combined constructs. Important symbols/config: globals `Global`, `GlobalArray`, `NormalUses(float*)`, templated `TemplUses(T*)`, and `Inst()`; checks that `deviceptr` stores `DeclRefExpr` operands and survives template instantiation/PCH. Dependencies/integration: relies on `OpenACCCombinedConstruct` AST printing and correct operand typing for pointer variables. Risks/study notes: intentionally minimal semantics; strongest value is as an AST shape reference for pointer clause operands in both dependent and instantiated forms.
