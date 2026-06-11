# Research: sources/llvm-project/clang/test/AST/template-implicit-vars.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/template-implicit-vars.cpp`
AST dump/PCH regression for implicit range-for variables in template instantiation. The visible contract is that instantiating `f(1)` produces two `__range` and one each `__begin` / `__end` `VarDecl`s marked `implicit used`; this guards synthesized-variable creation and serialization.
