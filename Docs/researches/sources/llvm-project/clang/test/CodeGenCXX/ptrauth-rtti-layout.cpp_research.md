# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-rtti-layout.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-rtti-layout.cpp`
RTTI layout test under ptrauth on Darwin vs ELF for `typeid(A)`. The vtable pointer inside `_ZTI1A` is signed in both cases, but Darwin also pointer-tags the name field differently; risk is ABI divergence in emitted `type_info` objects.
