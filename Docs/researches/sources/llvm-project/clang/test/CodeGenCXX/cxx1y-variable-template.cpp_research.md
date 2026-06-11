# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1y-variable-template.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-variable-template.cpp`
Purpose: exercises codegen for variable templates, nested static data members, guarded initialization, and thread-local instantiations. Important symbols include `extern_redecl`, `Outer<T>::Inner<U>::arr<V>`, namespace regressions `GH140622`, `PR35456`, and `PR42111`; checks cover linkage kinds, guard variables, and TLS wrapper/init code. Study note: useful for understanding how template variable instantiation interacts with ODR, dynamic initialization, and TLS guard lowering.
