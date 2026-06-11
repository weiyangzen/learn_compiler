# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-default-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-default-ast.cpp`
Purpose: AST dump test for `default(none)` and `default(present)` on combined constructs, including nested compute constructs and template instantiations. `NormalFunc` shows nested `kernels loop` and `serial loop`; `TemplFunc<T>` confirms default clauses survive pattern/instantiated ASTs. Integration role: minimal AST coverage for the `default` clause family. Risk/study note: clause values are simple enums, so most fragility is from surrounding construct nesting.
