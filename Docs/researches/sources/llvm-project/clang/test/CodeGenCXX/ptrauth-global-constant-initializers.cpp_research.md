# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-global-constant-initializers.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-global-constant-initializers.cpp`
Golden IR for signed vtable and VTT pointers in global initializers and constructors across single, multiple, and virtual inheritance on Darwin and ELF. Important globals are `g_b*`, `g_d*`, `g_vb*`, `g_d4`, `g_d5`; risk is constant-folded ptrauth encoding or constructor-store breakage.
