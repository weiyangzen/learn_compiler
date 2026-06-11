# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-vector-ast.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-vector-ast.cpp`
AST regression for `vector` clause parsing on orphaned and associated loops, including unnamed form, `vector(I)`, and `vector(length:expr)` with plain integers, template parameters, and user-defined conversions. `TemplUses` plus the concrete `uses()` function verify parent linkage under `parallel`, `kernels`, and `serial`, plus instantiation artifacts like `SubstNonTypeTemplateParmExpr` and user-defined conversion call nodes. The file’s integration role is narrower than the clause checker: it ensures AST fidelity for vector clause argument storage and compute-construct association, especially across PCH and templates.
