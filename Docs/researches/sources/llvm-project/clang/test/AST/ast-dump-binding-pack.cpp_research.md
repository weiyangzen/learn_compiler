# Research: sources/llvm-project/clang/test/AST/ast-dump-binding-pack.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-binding-pack.cpp`
Purpose: tests C++26 decomposition binding packs, including non-empty and empty packs, plus PCH behavior. Templates `foo`, `bar`, and `baz` exercise `BindingDecl` for head/rest/tail decomposition and pack expansion into `arr_2`; explicit instantiation via `void(*f)() = baz<int_pair>;` forces a concrete case. Integration is new structured-binding-pack AST support; risk is ongoing language-evolution churn in node kinds and pack representation.
