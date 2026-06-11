# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-attach-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-attach-ast.cpp`
Purpose: AST dump test for `attach` and `deviceptr` clauses on combined constructs. `NormalUses` and `TemplUses<T>` verify clause nodes contain direct `DeclRefExpr` references for pointer parameters in both pattern and instantiated forms. Integration role: locks AST emission for pointer-valued variable-list clauses on `parallel loop`. Risk/study note: simple by design; any clause AST refactoring will show up immediately.
