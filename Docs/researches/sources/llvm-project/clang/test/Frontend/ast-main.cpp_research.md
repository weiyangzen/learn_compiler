# Research: sources/llvm-project/clang/test/Frontend/ast-main.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/ast-main.cpp`
Purpose: same AST round-trip check for C++ templates and warning-bearing function body. Symbols/config: `S<T>::mf()` missing return, `fno-delayed-template-parsing`. Deps/integration: C++ AST serialization/codegen parity. Risks/study: templates and instantiated calls make this more realistic than the C version.
