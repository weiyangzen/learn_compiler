# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-reduction-ast.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-reduction-ast.cpp`
AST regression for `loop reduction(...)` covering operators `+`, `*`, `max`, `min`, `&`, `^`, `&&`, and `||`, again checked both directly and via PCH. `NormalFunc` verifies reduction clauses capture the intended variable references, while `TemplFunc<T>` covers dependent locals (`T t`, `typename T::IntTy i`) and dependent static members (`T::SomeFloat`) through `DependentScopeDeclRefExpr`; the instantiated `InstTy` path ensures those dependent forms collapse into concrete `DeclRefExpr` nodes. Its integration role is to lock down AST encoding of reduction operators and operand expressions, with main risk in dependent-name handling and in serialization of clause/operator metadata.
