# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-ast.cpp`
Purpose: AST regression for non-loop OpenACC compute constructs `parallel`, `serial`, and `kernels`. Important symbols/config: nested constructs in `NormalFunc`, template `TemplFunc<T>`, `_Pragma("acc kernels")`, and `useCtorType()` proving clause expressions may hold temporaries with destructors/conversions. Dependencies/integration: validates `OpenACCComputeConstruct` AST nodes, clause persistence through templates/PCH, and temporary materialization in clause expressions. Risks/study notes: useful bridge between combined-loop tests and base compute-construct AST behavior.
