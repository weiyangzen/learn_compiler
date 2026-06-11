# Research: sources/llvm-project/clang/test/CodeGenCXX/rtti-linkage.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-linkage.cpp`
Matrix test for RTTI linkage and visibility: incomplete types, anonymous namespaces, arrays, templates, local classes in inline/non-inline functions, key functions, and function types. The important study point is that ownership of RTTI symbols follows ODR/key-function and visibility rules, not just the surface `typeid` expression.
