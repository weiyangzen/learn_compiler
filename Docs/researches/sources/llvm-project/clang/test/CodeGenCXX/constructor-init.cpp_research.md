# Research: sources/llvm-project/clang/test/CodeGenCXX/constructor-init.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-init.cpp`
Broad constructor-initializer regression covering base/member order, arrays of class subobjects, copy-elision-adjacent cleanup, vtable availability during base init (`InitVTable`), zero-init before trivial default construction, synthesized template ctors, and defaulted special members for array fields (`PR10720`). Key symbols are `N`, namespace `InitVTable`, `PR13273`, template `X<T>`, and namespace `PR10720`; the main risk is misordered initialization or bad synthesized special-member code for arrays and polymorphic bases.
