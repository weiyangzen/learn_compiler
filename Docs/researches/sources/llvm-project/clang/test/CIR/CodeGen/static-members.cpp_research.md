# Research: sources/llvm-project/clang/test/CIR/CodeGen/static-members.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/static-members.cpp`
Purpose: checks inline static data members with non-trivial destructors and their global init functions. Important symbols are `S::hd`, `Outer::Inner::hd`, linkonce_odr comdat globals, `__cxx_global_var_init*`, and `__cxa_atexit` registration. Integration role: this validates CIR emission for C++17 inline static members and contrasts a current gap with OGCG guard-variable generation. Risks/study notes: the file explicitly documents that CIR does not yet emit OGCG-style guards for these linkonce_odr globals.
